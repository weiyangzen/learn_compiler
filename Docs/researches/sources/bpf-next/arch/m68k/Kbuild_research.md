# Research: sources/bpf-next/arch/m68k/Kbuild

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/Kbuild`
- Purpose: top-level arch object-directory selection for m68k subarchitectures.
- Important symbols/config: `obj-y += kernel/ mm/` always; per-platform directories are pulled in through `obj-$(CONFIG_...)`, including `68000/` for `CONFIG_M68000` and `coldfire/` for `CONFIG_COLDFIRE`.
- Dependencies/integration: consumed by Kbuild recursion; determines which platform trees are compiled into the architecture build.
- Risks/study notes: `CONFIG_SUN3X` includes both `sun3x/` and `sun3/`, so shared code assumptions matter. This file is purely build routing, not ordering-sensitive beyond normal Kbuild semantics.
