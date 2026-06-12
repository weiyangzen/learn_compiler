# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips16-attributes-6.c

## Purpose
Check that a MIPS16 caller reaches a NOMIPS16 helper when a builtin requires instructions unavailable in MIPS16 mode.

## Important APIs/Data Structures
Target builtins: `__builtin_mips_recip1_s`.
Defined entry points/helpers: `i1`, `f1`.

## Control Flow
A single MIPS16-visible wrapper calls a NOMIPS16 inline helper containing a MIPS-3D builtin. The test expects the helper to remain callable rather than inlined into unsupported ISA mode.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Target/ABI dependency is explicit in `dg-options`: `-mips16 addressing=absolute -mips3d forbid_cpu=octeon.*`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mips16 addressing=absolute -mips3d forbid_cpu=octeon.*`.

## Risks
- The file is tightly coupled to target-specific lowering rules, so backend refactors that preserve semantics may still require expected-output updates.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-mips16 addressing=absolute -mips3d forbid_cpu=octeon.*" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\trecip1.s\t`, `\tjal\ti1`.
