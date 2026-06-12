# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/htm-xl-intrin-1.c

## Purpose
This file validates PowerPC hardware transactional memory support, either by compiling HTM builtins/intrinsics to the expected instructions or by running a small behavioral check against HTM status encodings.

## Important APIs/Data Structures
`abort`, `foo`

## Control Flow
The test is organized as small one-purpose entry points (`foo`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Headers: `#include <htmxlintrin.h>`. Target gates: `/* { dg-require-effective-target powerpc_htm_ok } */`. Build options: `/* { dg-options "-O2 -mhtm" } */`.

## Integration Points
The test also integrates with GCC's HTM intrinsic headers, covering both the GNU builtin surface and the XL-compatibility wrapper layer where applicable.

## Risks
The main risk is silent drift between the source pattern and the exact backend optimization the file was written to pin down.

## Test/Build Signals
Mode: `/* { dg-do compile { target { powerpc*-*-* } } } */`.
