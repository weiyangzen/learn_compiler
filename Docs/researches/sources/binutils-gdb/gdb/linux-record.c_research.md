# Research: sources/binutils-gdb/gdb/linux-record.c

Source group: `group-000324-45bd1164d3fd`
Grouped report: `Docs/researches/groups/group-000324-45bd1164d3fd_research.md`

## `sources/binutils-gdb/gdb/linux-record.c`
- **Purpose:** Linux syscall-side support for GDB process record/replay. Given a canonical Linux syscall id plus architecture ABI metadata, it records registers/memory ranges that the syscall may modify so replay can reproduce state changes.
- **Important symbols/configuration:** Helper functions `record_mem_at_reg`, `record_linux_sockaddr`, and `record_linux_msghdr` convert register-held pointers and nested socket/message structures into `record_full_arch_list_add_mem` entries. The large `record_linux_system_call` switch is the core: it classifies each `gdb_syscall`, inspects syscall arguments via `regcache`, reads pointed-to metadata with `target_read_memory`, and records affected buffers or prompts on destructive syscalls (`exit`, `exit_group`, `reboot`, optionally `munmap`).
- **Dependencies:** Uses `regcache`, `gdbarch` endianness/type sizing, `record-full` APIs, target memory reads, and the ABI table from `linux_record_tdep`. It also relies on record-mode globals such as `record_debug` and `record_full_memory_query`.
- **Integration role:** This is the architecture-independent Linux syscall recorder. Arch-specific code is expected to map native syscall numbers into `enum gdb_syscall` and provide a populated `linux_record_tdep`; this file then applies Linux-ABI-specific recording rules across many syscalls.
- **Risks:** Coverage is intentionally incomplete; many syscalls/ioctls are unsupported or only partially modeled, and unsupported cases may stop recording. Several paths use fixed or heuristic sizes (`statx` 256 bytes, `clock_gettime64` 16 bytes, ad hoc `sysfs` size 10), so ABI mismatches would corrupt recording fidelity. Legacy multiplexors (`socketcall`, `ipc`, `ptrace`, `quotactl`) are especially brittle.
- **Study notes:** The function is easier to read as categories: simple output buffers, structured outputs, multiplexed syscalls, and explicit “unsupported/ask user” cases. `linux_record_tdep` fields are essential context; this file does little without those per-arch sizes and ioctl values.
