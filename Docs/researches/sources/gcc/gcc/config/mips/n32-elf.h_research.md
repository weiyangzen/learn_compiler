# Research: sources/gcc/gcc/config/mips/n32-elf.h

## Purpose
This is a minimal target overlay for embedded N32 ELF configurations. It tweaks label syntax and forces 64-bit `long double` size for this subtarget.

## Important APIs/data structures
- `LOCAL_LABEL_PREFIX "."`: uses standard ELF local labels instead of older IRIX-style `$` labels.
- `NO_DOLLAR_IN_LABEL`: forces periods rather than dollar signs in special C++ assembler names.
- `MIPS_LONG_DOUBLE_TYPE_SIZE 64`: overrides the core default to make N32 use 64-bit `long double`.

## Control flow
There is no dynamic control flow. The file simply undefines and redefines a small set of macros that downstream assembler emission and type layout code consult during compilation.

## Dependencies
- Depends on core MIPS target headers providing the original macro definitions and type layout machinery.
- Assumes GCC type layout code consumes `MIPS_LONG_DOUBLE_TYPE_SIZE`.
- Assumes assembler naming logic respects `LOCAL_LABEL_PREFIX` and `NO_DOLLAR_IN_LABEL`.

## Integration points
- Affects symbol emission for local labels and special C++ names.
- Affects front-end and middle-end type layout for `long double` on this subtarget.
- Meant to be layered onto the generic MIPS configuration rather than used standalone.

## Risks
- The forced 64-bit `long double` choice is ABI-significant; changing it would break binary compatibility.
- Label-format changes affect assembler compatibility and interoperability with existing runtime objects or debugging tools.
- Because the file is tiny, it is easy to underestimate the ABI impact of each macro.

## Test/build signals
- Assembly output should show `.`-prefixed local labels and no dollar signs in the affected symbol forms.
- Type layout checks for `sizeof(long double)` under N32 should resolve to 8 bytes.
- ABI mismatches would surface in library interoperability, debug symbol handling, or language runtime tests.
