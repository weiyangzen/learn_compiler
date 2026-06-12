# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips16-attributes-5.c

## Purpose
Check which inline functions stay out-of-line when caller and callee ISA modes differ, and which calls are eliminated by inlining.

## Important APIs/Data Structures
Defined entry points/helpers: `i1`, `i2`, `i3`, `i4`, `f1`, `f2`, `f3`, `f4`.

## Control Flow
Four inline helpers are referenced from callers with differing ISA-mode attributes. The interesting control-flow question is whether the helper bodies remain out-of-line and require a call, or get inlined away.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `(-mips16) addressing=absolute`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `(-mips16) addressing=absolute`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "(-mips16) addressing=absolute" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `i1:`, `i2:`, `i3:`, `i4:`, `\tjal\ti1`, ....
