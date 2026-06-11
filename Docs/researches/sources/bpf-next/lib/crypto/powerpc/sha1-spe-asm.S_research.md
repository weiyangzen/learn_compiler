# Research: sources/bpf-next/lib/crypto/powerpc/sha1-spe-asm.S

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/powerpc/sha1-spe-asm.S`
SPE-optimized SHA-1 transform `ppc_spe_sha1_transform` using SPE packed ops/macros to process blocks while explicitly saving/restoring SPE state. It depends on `PPC_SPE_SHA1_K` constants and kernel SPE enablement from the C wrapper; risk areas are context-save hygiene, endian load differences, and keeping the packed schedule/round macros aligned with SHA-1 semantics.
