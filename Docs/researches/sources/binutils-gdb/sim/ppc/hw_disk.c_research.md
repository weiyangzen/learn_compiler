# Research: sources/binutils-gdb/sim/ppc/hw_disk.c

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/hw_disk.c`
- Purpose/integration: generic block-device backend for `disk`, `cdrom`, and `floppy`, providing raw I/O plus instance methods used by boot firmware and disk-label logic.
- Important symbols/risks/study notes: `open_disk_image`, `hw_disk_init_address`, raw `hw_disk_io_*` paths, instance `read/write/seek`, and methods `max-transfer`, `block-size`, `#blocks`; it integrates with `pk_disklabel_create_instance`. Risks: size is inferred from file I/O success rather than stat, extended addressing is unsupported, and read-only behavior is name/property driven.
