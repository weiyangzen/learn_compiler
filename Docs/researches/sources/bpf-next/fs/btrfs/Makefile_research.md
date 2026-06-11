# Research: sources/bpf-next/fs/btrfs/Makefile

Source group: `group-003528-9e763b4e4419`
Grouped report: `Docs/researches/groups/group-003528-9e763b4e4419_research.md`

## `sources/bpf-next/fs/btrfs/Makefile`
- Purpose: build recipe for the Btrfs filesystem object and its optional subcomponents/tests.
- Key configuration: applies aggressive warning flags (`-Wextra`, missing prototypes/declarations, several conditional warnings) and assembles `btrfs-y` from many implementation units, with conditional additions for ACL, debug verification, zoned mode, fs-verity, and sanity tests.
- Integration/study notes: this is the concrete linkage map for the subsystem; it shows which objects are always core (`super.o`, `ctree.o`, `extent-tree.o`, etc.) versus gated by Kconfig. For repo study, it is the fastest way to identify the module boundary and test files compiled into developer builds.
