# Research: sources/bpf-next/drivers/platform/x86/intel/ifs/ifs.h

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/ifs/ifs.h`
- Purpose: shared ABI/header for Intel IFS internals, including long in-source documentation.
- Important symbols: MSR numbers, packed unions for hash/auth/test status encodings, `ifs_test_caps`, `ifs_test_msrs`, runtime state `struct ifs_data`, and `struct ifs_device`.
- Dependencies/integration: used by `core.c`, `load.c`, `runtest.c`, `sysfs.c`; exposes helper accessors from `miscdevice` back to enclosing `ifs_device`.
- Risks/study notes: comments define user-visible sysfs contract and software-defined error codes (`0xFD`, `0xFE`); unions are central to decoding hardware protocol.
