# Research: sources/bpf-next/include/linux/coredump.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/coredump.h`
Purpose: coredump subsystem interface for emitting core files and tracking VMA metadata.

- Important symbols: `struct core_vma_metadata`, `struct coredump_params`, `core_file_note_size_limit`, dump helpers (`dump_skip_to`, `dump_skip`, `dump_emit`, `dump_align`, `dump_user_range`), `vfs_coredump()`, ratelimited logging macros.
- Configuration: real API under `CONFIG_COREDUMP`; no-op logging and stub `vfs_coredump()` otherwise. `CONFIG_SYSCTL` additionally gates `validate_coredump_safety()`.
- Dependencies: MM, FS, signal info, task metadata, printk.
- Integration role: ELF/binfmt or architecture-specific coredump code uses these helpers to serialize data to the core file.
- Risks: `coredump_params` mixes file position, skip accounting, CPU, signal, and VMA metadata; correctness depends on coordinated updates. Logging macros read `current->comm` and TGID inline.
- Study notes: this header shows coredump emission is an append/skip protocol, not direct buffered formatting.
