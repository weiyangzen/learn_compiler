# Research: sources/bpf-next/include/crypto/internal/rsa.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/rsa.h`
RSA helper interface for parsing BER/DER public/private keys into `rsa_key`, setting child `akcipher` keys, and exporting PKCS#1-related templates. Important symbols are the raw component pointers/sizes in `rsa_key` and `rsa_set_key()`, which also bounds `crypto_akcipher_maxsize()` to `PAGE_SIZE`. Risks are encoded-key parsing correctness and modulus-size assumptions used by padding wrappers.
