# Research: sources/bpf-next/drivers/pmdomain/Makefile

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/Makefile`
Purpose: build manifest for the pmdomain subtree. Important symbols/configuration: `obj-y` subdirectory inclusions for each vendor block and the common `core.o governor.o` objects. Dependencies: Kbuild only. Integration role: ensures subdirectories are descended into and the generic PM-domain core/governor objects are always built for the subtree. Risks: build-order and inclusion are explicit; missing entries would remove a family entirely. Study notes: unlike many subtrees, vendor directories are unconditional `obj-y`; actual per-driver gating happens inside each subdirectory Makefile/Kconfig.
