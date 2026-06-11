# Research: sources/bpf-next/tools/testing/selftests/efivarfs/open-unlink.c

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/efivarfs/open-unlink.c`
Purpose: validates behavior when an efivarfs variable is created, possibly stripped of immutability, opened, unlinked, and then read from the still-open fd. Important symbols: `set_immutable()` / `get_immutable()` wrap `FS_IOC_{GET,SET}FLAGS`; main writes a 5-byte variable payload, clears immutable if needed, unlinks the path, and expects subsequent read not to yield data. Dependencies: efivarfs file semantics and `linux/fs.h` ioctls. Integration role: helper binary for the shell suite’s unlink-after-open test. Risks/study notes: directly writes a `uint32_t` through a `char` buffer cast, relying on host endianness matching expected attribute encoding.
