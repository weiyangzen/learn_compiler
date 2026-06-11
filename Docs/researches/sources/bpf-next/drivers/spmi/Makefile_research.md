# Research: sources/bpf-next/drivers/spmi/Makefile

Source group: `group-003313-409b9dba6478`
Grouped report: `Docs/researches/groups/group-003313-409b9dba6478_research.md`

## `sources/bpf-next/drivers/spmi/Makefile`
Purpose: build wiring for the SPMI framework and controller drivers.

Important symbols/configuration:
- Core objects under `CONFIG_SPMI`: `spmi.o`, `spmi-devres.o`.
- Controller objects keyed by their Kconfig symbols: Apple, HiSilicon, Qualcomm PMIC arbiter, MediaTek PMIF.

Dependencies:
- Pure Kbuild integration; object inclusion is entirely Kconfig-driven.

Integration role:
- Shows the split between framework/devres helpers and platform-specific controller implementations.

Risks:
- None in runtime behavior; the main takeaway is which files are intended as reusable framework support versus SoC-specific backends.

Study notes:
- `spmi-devres.o` is built with the core and is intended to be shared by multiple controller drivers in this directory.
