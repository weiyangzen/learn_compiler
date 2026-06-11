# Research: sources/bpf-next/arch/m68k/ifpsp060/src/ilsp.S

Source group: `group-000757-c2d9047e2704`
Grouped report: `Docs/researches/groups/group-000757-c2d9047e2704_research.md`

## `sources/bpf-next/arch/m68k/ifpsp060/src/ilsp.S`
Purpose: library-style integer support package entry layer for 68060 long integer instructions not directly implemented in hardware here: 64-bit divide, 64-bit multiply, and `cmp2` variants. The routines expose subroutine ABIs rather than trap-frame-based emulation.

Important symbols/configuration:
- Front branch table exports package entry points, then reserves future growth with `align 0x200`.
- `_060LSP__idivs64_` / `_060LSP__idivu64_` implement signed/unsigned `64/32 -> 32r:32q` division using a stack ABI:
  - inputs at `0x4(sp)` divisor, `0x8/0xc(sp)` dividend hi/lo, `0x10(sp)` result pointer.
  - results stored as remainder then quotient.
- Local frame bytes (`POSNEG`, `NDIVISOR`, `NDIVIDEND`, `DDSECOND`, `DDNORMAL`, `DDQUOTIENT`, `DIV64_CC`) hold sign and Knuth-algorithm scratch state.
- `ldclassical`, `lddknuth`, and `ldmm2` are the core division/multiply helpers; `lddknuth` is a direct multiword long division implementation.
- `_060LSP__imulu64_` / `_060LSP__imuls64_` implement 32x32->64 using four 16x16 partial products and carry propagation.
- `_060LSP__cmp2_{A,D}{b,w,l}_` normalize operands to longword form, then share `l_cmp2_cmp` to synthesize condition codes.

Dependencies:
- Pure assembly implementation; no cross-file calls are visible.
- Relies on integer/FPU-neutral calling convention, saved CC handling, and instructions like `tdivu.l`, `divu.w`, `mulu.w`, `movm`.
- Divide-by-zero intentionally replays a real `divu.w &0x0,%d0` to force an exception.

Integration role:
- This is the callable library counterpart to trap-based emulation: useful when code wants a subroutine emulation entry instead of an exception-driven path.
- Condition-code behavior is reproduced explicitly so callers can treat results like instruction emulation outputs.

Risks:
- Signed divide overflow handling is subtle; edge cases around `0x80000000` are hand-coded and easy to regress.
- The divide-by-zero path intentionally does not preserve the exact original fault PC; the comment admits OS accounting may point to the wrong place.
- `cmp2` support preserves selected incoming CC bits (`X/N/V`) and recomputes `Z/N`; consumers must match this exact convention.
- Heavy reliance on 16-bit decomposition means portability to other assemblers or slight syntax variants is low.

Study notes:
- `ldclassical` first fast-paths small divisors (`<= 0xffff`) before falling back to Knuth Algorithm D.
- Both multiply routines share the same partial-product structure; signed multiply differs only in sign normalization and two’s-complement postprocessing.
- `l_cmp2_cmp` is the compact reference for how Motorola’s `cmp2` condition codes are reconstructed from two compares.
