# Research: sources/gcc/libgcc/config/pa/milli64.S

## Purpose
This PA-RISC millicode assembly file supplies low-level libgcc helpers for dynamic calls, signed/unsigned division, signed/unsigned remainder, constant-division fast paths, and 32-bit integer multiply. It exists to implement operations that older PA hardware or particular GCC configurations cannot inline efficiently, while preserving PA millicode calling and unwind conventions.

## Important APIs/Data Structures
- `$$dyncall`: indirect-call trampoline that understands PA plabels and switches the return space/linkage state before branching.
- `$$divI`, `$$divoI`: signed 32-bit division, with `$$divoI` trapping on `INT_MIN / -1`.
- `$$divU`: unsigned 32-bit division.
- `$$remI`, `$$remoI`, `$$remU`: signed/unsigned remainder helpers.
- `$$divI_2` ... `$$divI_17`, `$$divU_3` ... `$$divU_17`: special constant-divisor routines used for selected small divisors.
- `$$mulI`: integer multiply routine used when PA2.0 is built without FP registers.
- Register aliases and frame-slot constants at the top of the file define the PA millicode ABI and unwind-sensitive stack layout.
- Section-selection macros (`SUBSPA_MILLI*`, `ATTR_*`, `GSYM`, `LSYM`) abstract ELF/COFF/SOM object formats.

## Control Flow
- `$$dyncall` checks whether the target is a plabel and either dereferences it or jumps directly, with separate Linux and non-Linux sequences for return-space handling.
- `$$divI`/`$$divoI` first detect `-1`, power-of-two divisors, and small constant divisors. If none match, they run a 32-step restoring division loop built from repeated `ds`/`addc` steps and then fix the quotient sign.
- `$$divU` follows the same overall pattern, but skips signed normalization and adds a special branch for divisors with the high bit set.
- `$$remI`/`$$remU` mirror the division logic but retain and post-correct the remainder rather than the quotient.
- `L_div_const` contains hand-derived reciprocal/shift/add algorithms for divisors such as 3, 5, 7, 9, 10, 12, 14, 15, and 17; some use iterative correction when dividing by `2**24 - 1`.
- `$$mulI` is a dense dispatch-table multiply engine: it chunks one operand bytewise, branches through a 256-entry microprogram table, and accumulates partial products with shift/add idioms.

## Dependencies
- Depends on PA assembler syntax and millicode calling conventions.
- Conditional behavior depends on `pa64`, `milliext`, `ELF`, `coff`, and `LINUX`.
- Division fast paths import sibling millicode symbols defined in this same file when built with the corresponding `L_*` feature macro.
- Unwindability depends on the fixed frame-slot constants and `.cfi_*` directives.

## Integration Points
- Wired into libgcc through build-time feature macros such as `L_divI`, `L_divU`, `L_remI`, `L_remU`, `L_div_const`, and `L_mulI`.
- Consumed by GCC-generated code when PA targets need helper calls for integer arithmetic or indirect calls.
- The small-divisor helpers are explicitly jumped to from the general division entry points, so correctness of those call tables is part of the public ABI surface.

## Risks
- Extremely architecture-specific code with many nullified branches, so small edits can silently break control flow.
- Unwind metadata and stack-slot constants are coupled; changing one without the other can break exception unwinding.
- Constant-division routines are mathematically delicate and optimized around 32-bit assumptions.
- Linux vs non-Linux plabel handling in `$$dyncall` is easy to regress because the two paths differ materially.

## Test/Build Signals
- The file is compiled piecemeal via `L_*` feature macros rather than as one monolithic object.
- Presence of `.cfi_startproc`, `.cfi_return_column`, and frame-slot comments indicates unwinding support is expected to work.
- Comments include cycle-count reasoning and explicit trap behavior, which are strong signals that runtime arithmetic tests and EH/unwind tests are the relevant validation points.
