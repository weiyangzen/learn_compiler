# Research: sources/bpf-next/include/crypto/xts.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/xts.h`
XTS-mode key verification helper for skciphers. `xts_verify_key()` enforces even split key sizes, stricter FIPS combined lengths (32 or 64 bytes), and non-identical data/tweak keys when FIPS or weak-key forbiddance is active, using `crypto_memneq()`. Study this when reading XTS mode setkey paths because policy enforcement is centralized here.
