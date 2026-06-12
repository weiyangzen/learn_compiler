# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips32-dsp-type.c

## Purpose
Check that simple vector add/sub C operations map to the expected core DSP arithmetic instructions.

## Important APIs/Data Structures
Type aliases: `char v4qi __attribute__ ((vector_size(4)))`, `short v2hi __attribute__ ((vector_size(4)))`.
Defined entry points/helpers: `add_v2hi`, `add_v4qi`, `sub_v2hi`, `sub_v4qi`.

## Control Flow
Each function is a minimal wrapper around one source-level operation. The file relies on the backend to pick the intended instruction sequence, and the dg-final scans are the real acceptance criteria.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mdsp`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mdsp`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-mdsp" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\taddq.ph\t`, `\taddu.qb\t`, `\tsubq.ph\t`, `\tsubu.qb\t`.
