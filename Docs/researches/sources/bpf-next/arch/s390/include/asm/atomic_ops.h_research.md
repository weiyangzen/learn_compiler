# Research: sources/bpf-next/arch/s390/include/asm/atomic_ops.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/atomic_ops.h`
Purpose/role: low-level atomic instruction selection layer. It provides plain and barriered arithmetic/bitwise operations, constant-immediate specializations, and zero-test variants for both 32-bit and 64-bit paths.

Dependencies/integration: feature-dependent split between z196 load-and-op instructions (`laa`, `lan`, `laag`, etc.) and older compare-and-swap retry loops. Risks/study notes: the “barrier” versions inject `bcr 14,0`, and the test helpers either inspect real condition codes or fall back to comparing returned old values against `-val`.
