# Research: sources/binutils-gdb/gdb/arc-linux-tdep.c

Source group: `group-000279-4df4f84ecf2e`
Grouped report: `Docs/researches/groups/group-000279-4df4f84ecf2e_research.md`

## `sources/binutils-gdb/gdb/arc-linux-tdep.c`
- Supplies GNU/Linux ARC OSABI behavior: signal trampoline recognition, Linux regset/core-note layouts, software single-step logic, breakpoint encoding, core-description selection, and SVR4/Linux shared-library integration.
- Two offset tables drive ABI mapping: `arc_linux_sc_reg_offsets` for `sigcontext` unwinding and `arc_linux_core_reg_offsets` for `.reg`/`NT_PRSTATUS`; both are tightly coupled to the ARC internal register numbering.
- `arc_linux_is_sigtramp` identifies the rt-sigreturn trampoline by raw instruction bytes with explicit endian conversion for ARC’s “middle-endian” code encoding; `arc_linux_sigcontext_addr` then hardcodes the `rt_sigframe` -> `ucontext` -> `sigcontext` layout.
- Single-step support is nontrivial: `arc_linux_software_single_step` handles ordinary control flow, delay slots via `BTA`, hardware loops via `LP_*` and `STATUS32.L`, and special libc atomic `LLOCK...SCOND` sequences via `handle_atomic_sequence`.
- Regset supply/collect helpers bridge core/native code and include the ARC-specific PC/ERET fixup: when collecting registers, PC is written into `ERET` because Linux resumes from `ERET`, not GDB’s pseudo stop PC.
- Risks/study notes: hardcoded signal-frame offsets are ABI assumptions that would break if kernel/user ABI changed; atomic stepping recognizes only a bounded heuristic pattern; and `arc_linux_iterate_over_regset_sections` always advertises `.reg-arc-v2`, so readers must tolerate absent/irrelevant content on non-ARCv2 targets.
