# Research: sources/bpf-next/drivers/input/gameport/Makefile

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/gameport/Makefile`
- Purpose: build wiring for the gameport subsystem.
- Important symbols/configuration: maps `CONFIG_GAMEPORT*` options to `gameport.o`, `emu10k1-gp.o`, `fm801-gp.o`, `lightning.o`, and `ns558.o`.
- Dependencies: driven entirely by Kconfig symbols.
- Integration role: separates the generic bus/core (`gameport.o`) from hardware port providers.
- Risks/study notes: no local logic; useful as the quickest index of which low-level drivers live under this directory.
