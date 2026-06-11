# Research: sources/bpf-next/fs/qnx4/Kconfig

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/qnx4/Kconfig`
- Purpose: declares build-time support for the read-only QNX4 filesystem driver.
- Important symbols/config: `QNX4FS_FS`, `depends on BLOCK`, `select BUFFER_HEAD`.
- Dependencies: requires block-device support and old buffer-head based I/O.
- Integration role: simple gate for the `qnx4` module in the Makefile.
- Risks: help text notes read-only status; any write-oriented code would be incomplete by design.
- Study notes: the “QNX 4 and QNX 6” wording in help is broader than the actual implementation here, which is clearly the QNX4 driver.
