# SSH Key

## Generate SSH Key

```bash
# RSA Key
ssh-keygen -t rsa -b 4096 -a 100 -f ~/.ssh/id_rsa -C "your_email@youremail.com"
# ECDSA Key (P-384)
ssh-keygen -t ecdsa -b 384 -a 100 -f ~/.ssh/id_ecdsa -C "your_email@youremail.com"
# Post-Quantum Key
ssh-keygen -t mldsa44-ed25519 -a 100 -f ~/.ssh/id_mldsa44_ed25519 -C "your_email@youremail.com"
```

- `-a <N>`: KDF rounds.

## Add key to ssh-agent

```bash
ssh-add -K /path/to/private_key
```
