# Research: sources/bpf-next/arch/s390/crypto/Makefile

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/crypto/Makefile`
- Purpose: object build map for s390 crypto components.
- Important symbols/configuration: conditional objects `aes_s390.o`, `paes_s390.o`, `prng.o`, `hmac_s390.o`, `phmac_s390.o`; unconditional `arch_random.o`.
- Dependencies/integration: mirrors Kconfig and other arch config symbols into build artifacts.
- Risks/study notes: compile-time feature selection is fragmented across multiple config symbols, not all visible in this subset.
