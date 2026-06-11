# Research: sources/bpf-next/lib/crypto/tests/Makefile

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/tests/Makefile`
- Purpose: build map from Kconfig test options to KUnit object files.
- Important symbols/config: `obj-$(CONFIG_...) += ...` entries for each suite.
- Dependencies/integration: pairs directly with `tests/Kconfig`; SHA-224 and SHA-384 tests are built under SHA256/SHA512 suite options respectively.
- Risks: missing or mismatched object names would silently drop test coverage at build time.
- Study notes: this file is the authoritative manifest of test translation units in the subset.
