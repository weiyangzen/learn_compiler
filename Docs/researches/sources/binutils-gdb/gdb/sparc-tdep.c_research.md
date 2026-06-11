# Research: sources/binutils-gdb/gdb/sparc-tdep.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc-tdep.c`
Core 32-bit SPARC architecture implementation: instruction decoding, ABI classification for arguments/returns, register/pseudo-register model, prologue analysis, frame unwinding, DWARF CFI integration, software single-step, breakpoint encoding, register-window load/store, and gregset/fpregset marshaling. Key symbols include `sparc_gdbarch_tdep` consumers like `sparc_analyze_prologue`, `sparc32_return_value`, `sparc_software_single_step`, `sparc_supply_rwindow`, `sparc32_supply_gregset`, and `sparc32_gdbarch_init`; dependencies span target descriptions, DWARF, frame API, inferior memory access, and Ravenscar registration. Risks/study notes: much logic is heuristic and instruction-pattern-based (stack-check skipping, prologue recognition, sigreturn stepping), StackGhost handling is threaded through frame/window paths, and several behaviors are 32/64-bit sensitive via pointer-bit checks even inside this “32-bit” file.
