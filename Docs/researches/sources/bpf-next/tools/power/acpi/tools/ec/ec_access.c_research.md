# Research: sources/bpf-next/tools/power/acpi/tools/ec/ec_access.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/tools/ec/ec_access.c`
Purpose: user-space tool for dumping, reading, or writing embedded controller bytes via debugfs.

Important symbols/configuration: target path is `SYSFS_PATH "/sys/kernel/debug/ec/ec0/io"`; modes are selected with `-r`, `-b`, `-w/-v`, optional `-s` sleep for change highlighting; `dump_ec()` prints a hex table and optionally marks changed bytes with `*`.

Dependencies: POSIX file I/O, GNU `getopt`, `err(3)`, and `basename()`.

Integration role: direct debug/inspection frontend for kernel EC debugfs support.

Risks/study notes: requires debugfs and sufficient privileges; validation rejects `write_value >= 255`, so `0xff` is incorrectly disallowed despite help text saying values up to `0xff` are valid; `usage()` exits immediately, making some later prints unreachable; hardcoded `ec0` limits multi-EC systems.
