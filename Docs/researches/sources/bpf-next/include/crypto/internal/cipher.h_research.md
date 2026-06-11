# Research: sources/bpf-next/include/crypto/internal/cipher.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/cipher.h`
Internal single-block cipher wrapper API (`crypto_cipher`) over generic `crypto_tfm`, used mainly by templates and simple block-mode implementations. Key pieces are allocation/free helpers, `crypto_cipher_setkey/encrypt_one/decrypt_one`, and spawn helpers for child ciphers. Integration role is providing block-primitive access beneath higher-level skcipher templates; risks are block-size/alignment assumptions and using this only for `CRYPTO_ALG_TYPE_CIPHER`, not stream/mode stateful transforms.
