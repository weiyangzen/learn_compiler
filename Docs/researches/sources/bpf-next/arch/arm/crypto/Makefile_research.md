# Research: sources/bpf-next/arch/arm/crypto/Makefile

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/crypto/Makefile`
Purpose: Build manifest for ARM crypto accelerators.

Important symbols/configuration: Maps config symbols to module objects and splits multi-object modules: `aes-arm-bs-y`, `aes-arm-ce-y`, `ghash-arm-ce-y`.

Dependencies/integration: Standard Kbuild object aggregation.

Risks/study notes: None beyond config/object naming consistency.
