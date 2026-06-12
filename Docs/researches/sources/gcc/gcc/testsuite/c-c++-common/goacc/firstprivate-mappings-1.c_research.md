# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/firstprivate-mappings-1.c

## Purpose
The file is a focused GCC testsuite case for firstprivate mapping behavior in OpenACC lowering. The leading comment frames it as: Verify OpenACC 'firstprivate' mappings. It centers on pragmas such as `#pragma acc parallel \`, `#pragma acc parallel \`, `#pragma acc parallel \`, `#pragma acc parallel \` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `parallel`; Notable clauses: `copyout`, `copy`, `if`, `vector`, `firstprivate`; Compile-time constants/macros: `HAVE_INT128`, `HAVE_INT128`, `DO_LONG_DOUBLE`, `V_EQ`; Entry points/helpers: `p`, `copyout`, `b`, `copyout`, `i`, `copyout`, `i128`, `copyout`, `flt_dbl`, `copyout`.

## Control Flow
Defines 22 functions (`p`, `copyout`, `b`, `copyout`, `i`, `copyout`, ...). Exercises OpenACC constructs `parallel` x11. Control skeleton contains 39 conditionals. DejaGnu annotations add 3 final dump scans.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering; Includes `<stdbool.h>`, `<stdint.h>`, `<string.h>`; Uses macros `HAVE_INT128`, `HAVE_INT128`, `DO_LONG_DOUBLE`, `V_EQ`; Requests compiler options such as `-fdump-tree-omplower`, `-fext-numeric-literals`, `-Wno-psabi`; Touches C runtime helpers `abort`.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Cross-references sibling or related tests such as `../../g++.dg/goacc/firstprivate-mappings-1.C`.

## Risks
Dump-shape assertions are tightly coupled to GCC lowering details and may break on benign IR reshaping.

## Test/Build Signals
Extra compile flags: `-fdump-tree-omplower`, `-fext-numeric-literals`, `-Wno-psabi`. 3 final scans.
