# Research: sources/bpf-next/fs/orangefs/orangefs-kernel.h

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/orangefs-kernel.h`
- Purpose: main OrangeFS internal API header, defining core structs, globals, inline helpers, macros, and cross-file declarations.
- Important symbols: `struct orangefs_kernel_op_s`, `struct orangefs_inode_s`, `struct orangefs_sb_info_s`, `struct orangefs_write_range`, state macros like `set_op_state_*`, helpers like `ORANGEFS_I()`, `orangefs_khandle_to_ino()`, `orangefs_set_timeout()`, and many externs.
- Dependencies: nearly every OrangeFS source includes this; it also pulls in many kernel headers and `orangefs-dev-proto.h`.
- Integration role: establishes the module’s shared vocabulary: op lifecycle, inode/sb private state, feature/config globals, service-operation flags, and function declarations across translation units.
- Risks: this header carries a lot of mutable global contract; incorrect understanding of op-state transitions, timeouts, or handle hashing will break multiple subsystems.
- Study notes: `orangefs_khandle_to_ino()` is not identity-preserving; it is a hash-like fold of the 16-byte handle into `ino_t`, so inode identity relies on the `orangefs_test_inode()` comparator, not the hash alone.
