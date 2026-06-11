# Research: sources/bpf-next/drivers/char/Makefile

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/char/Makefile`
- Purpose: build rules for the generic character-device directory.
- Important configuration: always builds `mem.o`, `random.o`, `misc.o`, and conditionally pulls many driver objects/subdirs including `adi.o` and `agp/`.
- Dependencies: individual objects are gated by `CONFIG_*` options set in `drivers/char/Kconfig` or subordinate Kconfigs.
- Integration role: this file maps Kconfig selections to objects and subdirectories.
- Risks: none beyond understanding build inclusion; `obj-y += agp/` means AGP subdir is always descended into, with its own object gating inside.
- Study notes: use this together with Kconfig to see that `adi.o` is built only with `CONFIG_ADI`, while the AGP backend is controlled in the AGP submenu.
