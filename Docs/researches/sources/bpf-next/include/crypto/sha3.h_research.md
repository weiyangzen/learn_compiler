# Research: sources/bpf-next/include/crypto/sha3.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/sha3.h`
Public SHA-3/SHAKE API with fixed digest sizes, rate/block constants, `sha3_state`, shared `__sha3_ctx`, incremental and one-shot digest/XOF operations, and explicit zeroization helpers. Integration role is common Keccak-family API. Risks are mode misuse: digest contexts and SHAKE contexts share machinery but squeezing cannot be followed by more absorb operations.
