# EX-NO-9-RSA-Algorithm

## AIM:
To Implement RSA Encryption Algorithm in Cryptography

## Algorithm:


Step 1: Design of RSA Algorithm  
The RSA algorithm is based on the mathematical difficulty of factoring the product of two large prime numbers. It involves generating a public and private key pair, where the public key is used for encryption, and the private key is used for decryption.

Step 2: Implementation in Python or C 
This algorithm can be implemented in languages like Python or C by performing large integer calculations for key generation, encryption, and decryption, utilizing libraries for modular arithmetic if necessary.

Step 3: Algorithm Description  
1. Key Generation:
   - Select two large prime numbers \( p \) and \( q \).
   - Calculate \( n = p \times q \), which will be used as the modulus.
   - Compute the totient \( \phi(n) = (p - 1)(q - 1) \).
   - Choose a public exponent \( e \) such that \( e \) is coprime with \( \phi(n) \).
   - Compute the private key \( d \), which is the modular inverse of \( e \) mod \( \phi(n) \).

2. Encryption:
   - Convert the plaintext message \( M \) into a numerical form \( m \) (such that \( 0 \le m < n \)).
   - Compute the ciphertext \( c \) using the formula: \( c = m^e \mod n \).

3. Decryption:
   - Use the private key \( d \) to recover \( m \) from \( c \) using: \( m = c^d \mod n \).
   - Convert \( m \) back into the original message \( M \).

Step 4: Mathematical Representation  
- Encryption: \( E(m) = m^e \mod n \)
- Decryption: \( D(c) = c^d \mod n \)

Step 5: **Security Foundation  
The security of RSA relies on the difficulty of factoring large numbers; thus, choosing sufficiently large prime numbers for \( p \) and \( q \) is crucial for security.

## Program:
```
#include <stdio.h>
#include <string.h>

#define MAX_LEN 100

/* Greatest common divisor (Euclid's algorithm) */
long long gcd(long long a, long long b)
{
    long long temp;

    while (b != 0) {
        temp = a % b;
        a = b;
        b = temp;
    }
    return a;
}

/* Check whether a number is prime */
int isPrime(long long num)
{
    long long i;

    if (num < 2) {
        return 0;
    }
    for (i = 2; i * i <= num; i++) {
        if (num % i == 0) {
            return 0;
        }
    }
    return 1;
}

/* Modular inverse of e mod phi (extended Euclidean algorithm) */
long long modInverse(long long e, long long phi)
{
    long long old_r = e, r = phi;
    long long old_s = 1, s = 0;
    long long q, temp;

    while (r != 0) {
        q = old_r / r;
        temp = r;     r = old_r - q * r;     old_r = temp;
        temp = s;     s = old_s - q * s;     old_s = temp;
    }
    return ((old_s % phi) + phi) % phi;
}

/* Compute (base ^ exp) mod mod by repeated squaring */
long long modPow(long long base, long long exp, long long mod)
{
    long long result = 1;

    base = base % mod;
    while (exp > 0) {
        if (exp % 2 == 1) {
            result = (result * base) % mod;
        }
        base = (base * base) % mod;
        exp = exp / 2;
    }
    return result;
}

int main(void)
{
    long long p = 61, q = 53;
    long long n, phi, e, d;
    long long cipher[MAX_LEN], plainNum[MAX_LEN], decNum[MAX_LEN];
    char message[] = "HELLO";
    char decrypted[MAX_LEN];
    int len, i;

    if (!isPrime(p) || !isPrime(q)) {
        printf("p and q must be prime numbers\n");
        return 1;
    }

    /* Key generation */
    n = p * q;
    phi = (p - 1) * (q - 1);
    e = 17;
    while (gcd(e, phi) != 1) {     /* e must be coprime with phi(n) */
        e += 2;
    }
    d = modInverse(e, phi);        /* d * e = 1 (mod phi(n)) */

    printf("RSA ALGORITHM\n");
    printf("-------------\n");
    printf("p = %lld, q = %lld\n", p, q);
    printf("n = p x q = %lld\n", n);
    printf("phi(n) = (p-1)(q-1) = %lld\n", phi);
    printf("Public key  (e, n) = (%lld, %lld)\n", e, n);
    printf("Private key (d, n) = (%lld, %lld)\n\n", d, n);

    len = (int)strlen(message);

    /* Encryption: c = m^e mod n (each character is its ASCII code) */
    for (i = 0; i < len; i++) {
        plainNum[i] = (long long)message[i];
        cipher[i] = modPow(plainNum[i], e, n);
    }

    /* Decryption: m = c^d mod n */
    for (i = 0; i < len; i++) {
        decNum[i] = modPow(cipher[i], d, n);
        decrypted[i] = (char)decNum[i];
    }
    decrypted[len] = '\0';

    printf("Plaintext message : %s\n", message);
    printf("Plaintext (ASCII) :");
    for (i = 0; i < len; i++) {
        printf(" %lld", plainNum[i]);
    }
    printf("\nCiphertext        :");
    for (i = 0; i < len; i++) {
        printf(" %lld", cipher[i]);
    }
    printf("\nDecrypted (ASCII) :");
    for (i = 0; i < len; i++) {
        printf(" %lld", decNum[i]);
    }
    printf("\nDecrypted message : %s\n", decrypted);

    if (strcmp(message, decrypted) == 0) {
        printf("Decryption successful: original message recovered\n");
    }
    return 0;
}

```

## Output:
<img width="671" height="462" alt="image" src="https://github.com/user-attachments/assets/a824a8f3-7654-4980-834f-74be95b1099f" />



## Result:
 The program is executed successfully.
