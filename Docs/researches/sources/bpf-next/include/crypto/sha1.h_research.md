# Research: sources/bpf-next/include/crypto/sha1.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/sha1.h`
Public SHA-1/HMAC-SHA1 constants, state structs, incremental and one-shot digest APIs, plus prepared HMAC key support. Integration role is compatibility hashing and helper reuse. Risks mirror MD5: legacy algorithm status, but careful zeroization and prepared-key reuse are explicitly documented.
