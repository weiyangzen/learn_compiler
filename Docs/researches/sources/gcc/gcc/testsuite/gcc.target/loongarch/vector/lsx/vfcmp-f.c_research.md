# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/vfcmp-f.c

## Purpose
This file validates how GCC maps vector floating comparisons to LSX comparison instructions for float lanes. It covers both direct relational operators and quiet comparison builtins with unordered-aware semantics.

## Important APIs/Data Structures
The file defines configurable macros `F`, `I`, and `VL`, then creates vector types `VF` and `VI`. Important functions include `compare_quiet_equal`, `compare_signaling_greater`, `compare_quiet_less`, `compare_quiet_unordered`, and the other predicate variants; the key builtins are `__builtin_isless`, `__builtin_islessequal`, `__builtin_isgreater`, `__builtin_isgreaterequal`, and `__builtin_isunordered`.

## Control Flow
The signaling-style comparisons load `*a`, block some motion with `asm("" ::: "memory")`, and assign the result of a vector relational expression directly to `*c`. The quiet and unordered-aware variants loop over lanes and synthesize the output mask element-by-element using scalar builtins, while the `check-function-bodies` comments specify the LSX `vfcmp.*.s` instructions that should appear.

## Dependencies
The file depends only on vector language extensions, compiler builtins, and the testsuite regex matcher. It is compiled with `-O2 -mlsx -fno-vect-cost-model`.

## Integration Points
This is an integration point between language-level floating comparison semantics and the LoongArch backend's choice of quiet versus signaling LSX compare instructions. The inline `asm` barriers help preserve the intended load/use structure for the regex checks.

## Risks
The function-body regexes are precise and can become brittle if scheduling or register allocation changes. The file also validates code shape rather than running numerical test vectors.

## Test/Build Signals
The pass condition is compile-time body matching via `check-function-bodies`. Each function must lower to the documented `vfcmp.*.s` sequence with the expected operand order and store behavior.
