# Research: sources/binutils-gdb/gdb/ia64-tdep.h

Source group: `group-000320-815799b3f400`
Grouped report: `Docs/researches/groups/group-000320-815799b3f400_research.md`

## `sources/binutils-gdb/gdb/ia64-tdep.h`
- Purpose: IA-64 target-dependence interface/header, defining register-number layout, target-specific inferior-call hooks, and the `ia64_gdbarch_tdep` extension block.
- Important symbols/configuration: exhaustive `IA64_*_REGNUM` constants for GR/FR/PR/BR/AR/NAT spaces, `ia64_infcall_ops`, and `ia64_gdbarch_tdep` members such as `sigcontext_register_address`, `pc_in_sigtramp`, `size_of_register_frame`, and `find_global_pointer_from_solib`.
- Dependencies: includes `gdbarch.h` and, conditionally, libunwind IA-64 headers plus `ia64-libunwind-tdep.h`.
- Integration role: shared contract between generic IA-64 code and OSABI/platform overrides; `ia64-vms-tdep.c` and `ia64-tdep.c` both rely on these declarations.
- The header makes clear that some registers exposed to GDB are synthetic abstractions over packed/raw target state, especially predicate registers and NaT bits.
- Risks/study notes: register numbering is ABI-critical and tightly coupled to `ia64_register_names[]` and regcache logic in `ia64-tdep.c`; any mismatch would corrupt unwinding, DWARF mapping, or pseudo-register access.
