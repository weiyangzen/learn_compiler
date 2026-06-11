# Research: sources/bpf-next/arch/m68k/include/asm/linkage.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/linkage.h`
Purpose: m68k linkage/alignment definitions and `asmlinkage_protect*` macros to stop GCC from reusing caller-owned stack argument slots. Important symbols are `__ALIGN`, `__ALIGN_STR`, and the `__asmlinkage_protect0..6` family. Integration role is ABI hygiene for low-level entry/exit code and syscall-like functions. Risk/study note: compiler-behavior assumptions are explicit here; changing calling convention details can invalidate the trick.
