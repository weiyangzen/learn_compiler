# Research: sources/binutils-gdb/gdb/amd64-linux-tdep.c

Source group: `group-000278-125ffdc19d02`
Grouped report: `Docs/researches/groups/group-000278-125ffdc19d02_research.md`

## `sources/binutils-gdb/gdb/amd64-linux-tdep.c`
Purpose: Linux/x86-64 and x32 OSABI glue for GDB. It binds generic AMD64 machinery to Linux-specific register layouts, signal trampolines, syscall handling, core-note formats, TLS lookup, CET shadow stack, LAM tag stripping, DTrace probe patching, and process record/replay.

Important symbols/configuration:
- `amd64_linux_gregset_reg_offset` and `amd64_linux_sc_reg_offset` hardcode Linux `struct user` and `struct sigcontext` register offsets, including `fs_base`, `gs_base`, and pseudo-register `orig_rax`.
- `amd64_linux_sigtramp_*` functions detect `__restore_rt` by byte pattern, with separate x32 trampoline bytes.
- `amd64_canonicalize_syscall` is the large amd64/x32-to-`gdb_syscall` translation table used by process record.
- `amd64_linux_record_tdep` / `amd64_x32_linux_record_tdep` embed ABI sizes, argument-register mappings, and ioctl constants for syscall replay.
- `amd64_linux_lam_untag_mask` parses `/proc/<pid>/status` `untag_mask:` to clear non-address bits for watchpoints.
- `amd64_linux_shadow_stack_*` and `amd64_linux_dwarf2_prev_ssp` add CET user shadow-stack support to writes, unwinding, and core notes.

Dependencies/integration:
- Extends `i386_gdbarch_tdep` via `amd64_linux_init_abi_common`, then registers Linux and x32 OSABIs in `INIT_GDB_FILE`.
- Uses external helpers from Linux record/replay, TLS/SVR4 solib handling, xsave/xstate parsing, DTrace expression building, DWARF unwinding, and CET/x86 helpers.
- Core files integrate via `.reg`, `.reg2`, `.reg-xstate`, and optional `.reg-ssp` sections.

Risks:
- Many offsets and struct sizes are kernel-ABI constants; drift or partial support breaks unwinding/replay subtly.
- Syscall support is allowlist-based; unknown syscalls hard-fail process record.
- LAM parsing assumes `/proc/<pid>/status` contains a parseable `untag_mask:` line.
- Shadow-stack logic depends on `/proc/PID/smaps`-style range detection and target register availability.

Study notes:
- This file is the main Linux-specific extension layer on top of `amd64-tdep.c`.
- The x32 path is not just “32-bit pointers”: it reuses AMD64 registers/instructions with different syscall numbers and ABI sizes.
- `write_pc` clearing `orig_rax` is a key Linux-specific correctness fix for interrupted syscalls.
