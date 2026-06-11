# Research: sources/bpf-next/arch/mips/math-emu/ieee754.h

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/ieee754.h`
- Purpose: public interface and core type definitions for the MIPS software IEEE754 emulator.
- Important symbols: `union ieee754dp`, `union ieee754sp`, exception/class constants, compare-op constants, `_ieee754_csr`, `ieee754_csr` accessor onto `current->thread.fpu.fcr31`, and the large set of SP/DP function prototypes.
- Dependencies/integration: depends on kernel task state and MIPS bitfield layout macros; special-value accessors bind to the arrays from `ieee754.c`.
- Risks: direct overlay of `fcr31` via `ieee754_csr` makes emulator correctness sensitive to exact CSR bit layout and current-thread context. NaN and ABS/NEG behavior is mode-dependent via `nan2008` and `abs2008`.
- Study notes: this header is the semantic center of the emulator; most `.c` files are narrow operators built around these unions, macros, and CSR flags.
