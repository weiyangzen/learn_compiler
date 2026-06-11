# Research: sources/elfutils/backends/x86_64_unwind.c

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/backends/x86_64_unwind.c`
- Purpose: Provides fallback frame-pointer-based unwinding when no CFI is available.
- Key symbols: `x86_64_unwind` treats DWARF reg 6 as `rbp` and 7 as `rsp`, reads previous frame pointer and return address from memory at `[rbp]` and `[rbp+8]`, then updates FP, SP, and PC via callbacks.
- Dependencies/integration/risks: Depends on callback-based register/memory access, not OS APIs directly. Integration role is last-resort unwinding for live/core/sample flows. Risks: assumes standard frame-pointer layout, can mis-unwind frameless/optimized code, and only checks for non-advancing SP after mutating state.
