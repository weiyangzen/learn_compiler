# Research: sources/gcc/gcc/testsuite/gcc.target/vax/ffshi.c

## Purpose
This peephole-oriented VAX test verifies that `__builtin_ffs` lowers to the native `ffs` instruction width appropriate for the operand size, rather than expanding into a slower synthesized sequence. For `ffs*` variants it also checks the post-processing needed to match GCC's one-based builtin result.

## Important APIs/Data Structures
The file defines a mode-qualified integer typedef and a single helper function `ffshi` that applies `__builtin_ffs` to a dereferenced pointer operand. The only external API surface is the builtin itself plus DejaGnu's RTL and assembler scanners.

## Control Flow
The function loads the target-width value through a pointer, invokes the builtin, and returns the result. In `ffs*` variants the expected assembly shows the native `ffs` instruction followed by a branch, negate, and increment sequence that converts the hardware result into the C builtin contract.

## Dependencies
The file depends on `-fdump-rtl-peephole2`, the VAX backend's builtin expansion, and compile-time DejaGnu scanning. The directives are `/* { dg-do compile } */`, `/* { dg-options "-fdump-rtl-peephole2" } */`, `/* { dg-skip-if "code quality test" { *-*-* } { "-O0" "-O1" } { "" } } */`, `/* { dg-final { scan-rtl-dump-times "Splitting with gen_peephole2" 1 "peephole2" } } */`, `/* { dg-final { scan-assembler "\tffs \\\$0,\\\$16," } } */`.

## Integration Points
These tests cover the bridge between GCC builtins and VAX bit-scan instructions. They are especially relevant to the peephole stage because the final `ffs` form can emerge only after the compiler recognizes and rewrites a more generic bit-search sequence.

## Risks
Builtin lowering is sensitive to operand width, undefined-zero semantics for `ctz`, and late combine/peephole decisions. A backend change that chooses an alternate legal sequence would fail the expected `ffs` mnemonic check.

## Test/Build Signals
The file expects a specific number of peephole2 splits and a matching `ffs` assembler pattern. The explicit checks are: /* { dg-final { scan-rtl-dump-times "Splitting with gen_peephole2" 1 "peephole2" } } */; /* { dg-final { scan-assembler "\tffs \\\$0,\\\$16," } } */.
