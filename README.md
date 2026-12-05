# Lab-Exercises---11---Elliptic-Curve-Cryptography
# AIM.
To implement Elliptic Curve Cryptography (ECC) using Python.
# ALGORITHM
1.Select an elliptic curve equation y² = x³ + ax + b (mod p).

2.Choose the values of a, b and prime number p.

3.Select a generator point G on the curve.

4.Generate a private key for each user.

5.Calculate the public key using elliptic curve point multiplication.

6.Exchange the public keys.

7.Calculate the shared secret key using the receiver's public key and the user's private key.

8.Compare both shared keys.

9.If both keys are equal, ECC key exchange is successful.

# PROGRAM
```


# Elliptic Curve Cryptography (ECC)

# Curve equation: y^2 = x^3 + ax + b (mod p)

p = 17
a = 2
b = 2

# Generator point
G = (5, 1)

# Point addition function
def point_add(P, Q):

    if P is None:
        return Q

    if Q is None:
        return P

    x1, y1 = P
    x2, y2 = Q

    # Point and its inverse
    if x1 == x2 and (y1 + y2) % p == 0:
        return None

    # Calculate slope
    if P == Q:
        m = ((3*x1*x1 + a) *
             pow(2*y1, -1, p)) % p
    else:
        m = ((y2-y1) *
             pow((x2-x1) % p, -1, p)) % p

    # Calculate new point
    x3 = (m*m - x1 - x2) % p
    y3 = (m*(x1-x3) - y1) % p

    return (x3, y3)


# Point multiplication function
def point_multiply(k, P):

    result = None
    current = P

    while k > 0:
        if k % 2 == 1:
            result = point_add(result, current)

        current = point_add(current, current)
        k = k // 2

    return result


# ECC Key Generation
private_key = 7
public_key = point_multiply(private_key, G)

print("Private Key:", private_key)
print("Public Key:", public_key)

# Shared secret calculation
alice_private = 5
bob_private = 7

alice_public = point_multiply(alice_private, G)
bob_public = point_multiply(bob_private, G)

alice_shared = point_multiply(alice_private, bob_public)
bob_shared = point_multiply(bob_private, alice_public)

print("Alice Public Key:", alice_public)
print("Bob Public Key:", bob_public)

print("Alice Shared Key:", alice_shared)
print("Bob Shared Key:", bob_shared)

if alice_shared == bob_shared:
    print("ECC Key Exchange Successful!")
```
# OUTPUT

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f940a193-a03c-4735-b55e-c459760ccee1" />

# RESULT
Thus, the Elliptic Curve Cryptography (ECC) Algorithm was implemented and executed successfully.

