# Research: sources/bpf-next/include/linux/kgdb.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kgdb.h`
- Purpose: shared interface between KGDB core, architecture backends, and KGDB I/O drivers.
- Important symbols/config: `CONFIG_KGDB` gates the real interface. Key state includes `kgdb_connected`, breakpoint/single-step atomics, thread tracking pointers, `struct kgdb_bkpt`, `struct kgdb_arch`, and `struct kgdb_io`. Architecture hooks cover register conversion, exception handling, breakpoint setup/removal, CPU roundup, and program-counter control.
- Integration role: architecture code plugs into this contract, and transport drivers expose read/write/init hooks through `kgdb_register_io_module()`. Core exception entry uses `kgdb_handle_exception()` and related helpers.
- Dependencies/risks/study notes: pulls in kprobes and optionally `asm/kgdb.h`; `kgdb_within_blocklist()` ties KGDB breakpoint legality to the kprobe blacklist when configured. This is highly architecture-sensitive: missing or partial arch implementations change what packets or breakpoint types work. The many optional callbacks and compile-time fallbacks are worth tracing before assuming debugger features exist.
