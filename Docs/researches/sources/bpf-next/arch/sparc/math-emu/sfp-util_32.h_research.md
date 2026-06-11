# Research: sources/bpf-next/arch/sparc/math-emu/sfp-util_32.h

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/math-emu/sfp-util_32.h`
Machine-specific support layer for 32-bit soft-fp. It provides inline asm helpers `add_ssaaaa`, `sub_ddmmss`, `umul_ppmm`, and a very important inline `udiv_qrnnd`, sets `UDIV_NEEDS_NORMALIZATION` to `0`, defines `abort()` as `return 0`, and maps byte order macros.

This header is the bridge between generic soft-fp algorithms and SPARC32 primitives. The key risk is that these macros encode ABI and arithmetic assumptions directly in inline asm, so they are correctness-critical for the entire emulation stack.
