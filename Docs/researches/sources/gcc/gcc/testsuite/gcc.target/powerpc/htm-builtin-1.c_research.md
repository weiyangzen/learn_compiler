# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/htm-builtin-1.c

## Purpose
This file validates PowerPC hardware transactional memory support, either by compiling HTM builtins/intrinsics to the expected instructions or by running a small behavioral check against HTM status encodings.

## Important APIs/Data Structures
`__builtin_get_texasr`, `__builtin_get_texasru`, `__builtin_get_tfhar`, `__builtin_get_tfiar`, `__builtin_set_texasr`, `__builtin_set_texasru`, `__builtin_set_tfhar`, `__builtin_set_tfiar`, `__builtin_tabort`, `__builtin_tabortdc`

## Control Flow
The test is organized as small one-purpose entry points (`use_builtins`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Target gates: `/* { dg-require-effective-target powerpc_htm_ok } */`. Build options: `/* { dg-options "-O2 -mhtm -save-temps" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
Assembler regexes are brittle when instruction mnemonics, scheduling notes, or aliases change. Tests that inspect verbose asm annotations depend on backend debug-print formatting in addition to instruction choice.

## Test/Build Signals
Mode: `/* { dg-do assemble { target { powerpc*-*-* } } } */`. Post-build checks: `/* { dg-final { scan-assembler-times "tbegin\\." 1 } } */`; `/* { dg-final { scan-assembler-times "tend\\." 2 } } */`; `/* { dg-final { scan-assembler-times "tabort\\." 2 } } */`; `/* { dg-final { scan-assembler-times "tabortdc\\." 1 { target lp64 } } } */`.
