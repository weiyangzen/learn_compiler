# Research: sources/binutils-gdb/gdb/linux-tdep.h

Source group: `group-000325-e4fda0afd030`
Grouped report: `Docs/researches/groups/group-000325-e4fda0afd030_research.md`

## `sources/binutils-gdb/gdb/linux-tdep.h`
- Purpose: public declaration surface for the Linux target-dependent support implemented in `linux-tdep.c`.
- Important symbols:
  - Memory tagging/shadow stack queries: `linux_address_in_memtag_page`, `linux_address_in_shadow_stack_mem_range`.
  - Signal translation: `linux_gdb_signal_from_target`, `linux_gdb_signal_to_target`.
  - Displaced stepping API: `linux_displaced_step_location`, `linux_displaced_step_prepare`, `linux_displaced_step_finish`, `linux_displaced_step_copy_insn_closure_by_addr`, `linux_displaced_step_restore_all_in_ptid`.
  - ABI/bootstrap helpers: `linux_init_abi`, `linux_is_uclinux`, `linux_get_hwcap`, `linux_get_hwcap2`.
- Dependencies/integration:
  - Exposes hooks used by architecture-specific Linux back ends.
  - Pulls in `bfd.h`, displaced stepping, and `solib.h`; callers need GDB core types like `gdbarch`, `thread_info`, `inferior`, `target_waitstatus`.
- Risks:
  - Thin header; the main risk is that these APIs encode Linux-specific assumptions and are reused by per-arch code without local validation.
  - Overloaded `linux_get_hwcap`/`linux_get_hwcap2` variants rely on either explicit auxv inputs or current inferior globals.
- Study notes:
  - This header is the contract layer: if tracing Linux support adoption in an architecture port, start at `linux_init_abi` and the displaced-step helpers here.
