# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/fesd-baseonly.c

## Purpose
This file is a GCC testsuite case for DWARF debug-info emission. It uses struct definitions and references, pointer or function-pointer types to keep the stimulus small while forcing the compiler to exercise the `fesd-baseonly.c` scenario.

## Important APIs/Data Structures
- Named types: struct timespec, struct itimerspec, struct gstruct_head_ordy_defn_var_base, struct gstruct_base_ordy_defn_var_base
- Function definitions: base_function
- Top-level objects or constants: struct timespec base_var8; struct itimerspec *base_var9; struct gstruct_head_ordy_defn_var_base base_var1; struct gstruct_base_ordy_defn_var_base base_var2
- Harness observables: 43 assembler/tree scan directive(s) look for exact emitted artifacts

## Control Flow
The file defines 1 function(s). Control flow is still compact, with 1 `return`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Local includes within the listed subset: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/fesd-baseonly.h
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Targets DWARF/debug emission, so its real integration point is the front-end to debug-writer pipeline rather than program execution.
- Cross-file integration is limited to the listed sibling headers; include order and visibility are part of the tested contract.

## Risks
- Exact `scan-assembler` or related checks are brittle if GCC renames sections, changes formatting, or emits semantically equivalent debug records differently.
- The reduced cross-file setup means subtle include-order or forward-declaration changes can invalidate the intended scenario quickly.

## Test/Build Signals
- // { dg-do compile }
- // { dg-options "-gdwarf -dA -femit-struct-debug-baseonly -fno-eliminate-unused-debug-symbols" }
- Post-compile checks: 19 `scan-assembler-not`, 43 `scan-assembler`.
