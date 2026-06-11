# Research: sources/bpf-next/samples/vfs/test-statx.c

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/samples/vfs/test-statx.c`
- Purpose: exerciser for the `statx()` syscall that prints human-readable metadata or raw hex dump of the returned struct.
- Important symbols: private `statx()` syscall wrapper, `print_time()`, `dump_statx()`, and `dump_hex()`. CLI switches adjust sync behavior, symlink following, basic stats mask, automount suppression, and raw dumping.
- Dependencies/integration: uses Linux `stat.h`/`fcntl.h` UAPI and works around libc symbol/header conflicts by temporarily redefining `statx` names during include.
- Risks/study notes: prints only requested/returned fields based on `stx_mask`, so output varies by filesystem/kernel. The attribute visualization string is hardcoded to current known flag positions; extending kernel bits would require updating that representation.
