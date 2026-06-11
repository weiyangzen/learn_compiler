# Research: sources/bpf-next/drivers/fwctl/Makefile

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/fwctl/Makefile`
Purpose: build wiring for the fwctl core and vendor backends.

Important symbols/configuration: `obj-$(CONFIG_FWCTL) += fwctl.o` builds the core composite object from `main.o`; vendor config symbols add `bnxt/`, `mlx5/`, and `pds/`.

Dependencies/integration: vendor modules only appear when both the core/vendor Kconfig symbols are enabled. This file makes the core a required anchor for vendor drivers that call exported FWCTL namespace symbols.

Risks/study notes: no conditional linkage magic beyond standard kbuild aggregation. Names suggest each vendor subdir builds a single module.
