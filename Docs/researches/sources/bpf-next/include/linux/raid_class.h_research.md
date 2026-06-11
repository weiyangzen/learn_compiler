# Research: sources/bpf-next/include/linux/raid_class.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/raid_class.h`
Generic RAID visualization/class-device layer built on transport classes. Important symbols are `raid_template`, `raid_function_template`, state/level enums, `raid_data`, and the `DEFINE_RAID_ATTRIBUTE` accessor macros; risks are `BUG_ON()` if class-device lookup fails and the fact that enums act as a common cross-driver presentation contract.
