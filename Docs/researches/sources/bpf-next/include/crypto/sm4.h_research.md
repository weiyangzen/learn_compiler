# Research: sources/bpf-next/include/crypto/sm4.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/sm4.h`
Public SM4 block-cipher constants, key schedule context, round constants/S-box exports, and key expansion/block encrypt-decrypt prototypes. Integration role is common definitions for SM4 implementations and wrappers. Risks are low at interface level; key schedule generation is the validation choke point since only invalid key size/pointer should fail.
