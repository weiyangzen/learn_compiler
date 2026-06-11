# Research: sources/bpf-next/include/linux/bits.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/bits.h`
Purpose: fundamental bit-mask and typed-bit helper definitions used throughout the kernel.

Important symbols/configuration: index helpers (`BIT_MASK`, `BIT_WORD`, `BIT_ULL_MASK`, `BIT_ULL_WORD`), width constants (`BITS_PER_BYTE`, `BITS_PER_TYPE`), typed contiguous masks (`GENMASK_TYPE`, `GENMASK`, `GENMASK_U*`), and typed single-bit macros (`BIT_TYPE`, `BIT_U8/U16/U32/U64`). In C mode, argument validation uses `BUILD_BUG_ON_ZERO`, `const_true()`, `type_max()`, and shift-overflow diagnostics; asm mode falls back to unchecked `__GENMASK*`.

Dependencies: `vdso/bits.h`, `uapi/linux/bits.h`, then in C mode `build_bug.h`, `compiler.h`, `overflow.h`.

Integration role: baseline macro layer underneath `bitops.h`, `bitmap.h`, block code, and almost any subsystem encoding bitfields.

Risks: these macros intentionally turn invalid masks into build failures or warnings; code that assumes runtime evaluation will not work. Assembly consumers do not get input validation.

Study notes: `GENMASK_TYPE()` is the key abstraction: it enforces ordering and width-fit while remaining constant-expression friendly.
