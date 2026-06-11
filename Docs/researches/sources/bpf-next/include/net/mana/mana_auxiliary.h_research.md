# Research: sources/bpf-next/include/net/mana/mana_auxiliary.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/mana/mana_auxiliary.h`
Purpose: minimal wrapper for exposing MANA devices on the auxiliary bus. Key symbol is `struct mana_adev`, which embeds `struct auxiliary_device` and a `struct gdma_dev *`. Dependencies are `mana.h` and `<linux/auxiliary_bus.h>`; integration role is lightweight plumbing for subdevice-style registration. Risks/study notes: no include guard is present in this snippet, so safe inclusion depends on surrounding build discipline or prior transitive guards.
