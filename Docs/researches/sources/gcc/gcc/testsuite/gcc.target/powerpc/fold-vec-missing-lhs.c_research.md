# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-missing-lhs.c

## Purpose
This is a regression compile test for incomplete vector expressions. It exercises `vec_add` calls whose value is sometimes discarded so GCC does not ICE while attempting to fold an expression without a usable LHS.

## Important APIs/Data Structures
`vec_add`, `vector signed short`, `vector bool short`, `test1_nolhs`, `test2_nolhs`

## Control Flow
The test is organized as small one-purpose entry points (`test1_nolhs`, `test2_nolhs`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Headers: `#include <altivec.h>`. Target gates: `/* { dg-require-effective-target powerpc_altivec } */`. Build options: `/* { dg-options "-maltivec" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction.

## Risks
The main risk is silent drift between the source pattern and the exact backend optimization the file was written to pin down.

## Test/Build Signals
Mode: `/* { dg-do compile } */`.
