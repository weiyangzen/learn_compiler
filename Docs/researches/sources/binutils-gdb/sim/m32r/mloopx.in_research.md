# Research: sources/binutils-gdb/sim/m32r/mloopx.in

Source group: `group-000622-08ee947958c3`
Grouped report: `Docs/researches/groups/group-000622-08ee947958c3_research.md`

## `sources/binutils-gdb/sim/m32r/mloopx.in`
Purpose: main-loop template for `m32rx`, structurally parallel to `mloop2.in`.

Important symbols/configuration: same core helpers as `mloop2.in`: `emit_par_finish`, `emit_16`, `emit_parallel`, `emit_full_parallel`, `emit_32`, and their traced/profiled variants. `xextract-pbb` handles misaligned fetch, 32-bit instructions, serial 16-bit pairs, true parallel pairs, and the `trap || insn` special case. Full execution includes `semx-switch.c`.

Dependencies: generated m32rx decode/emit helpers, generated `semx-switch.c`, and build-time `-parallel-write` support from `local.mk`.

Integration role: this is the execution/block-compilation template that makes m32rx’s parallel instruction model work with the generated decoder and semantic pseudo-instructions from `decodex.c`.

Risks: same multi-entry expansion and writeback-order risks as `mloop2.in`. Comments note deferred/unfinished handling around exceptions and potential optimization of trivial parallel cases like second-slot nop. The template assumes the second slot in a parallel pair is never a CTI, which is an architectural constraint that must match decode/ISA generation.

Study notes: read this together with `decodex.c` and `decodex.h`: `mloopx.in` explains why the decoder exposes `PAR_*` and `WRITE_*` pseudo-instruction IDs and how those extra descriptors are actually consumed.
