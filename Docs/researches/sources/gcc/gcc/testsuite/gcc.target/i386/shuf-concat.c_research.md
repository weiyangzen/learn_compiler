# Research: sources/gcc/gcc/testsuite/gcc.target/i386/shuf-concat.c

## Purpose
This compile-only SSE2 test verifies that GCC simplifies a `shufpd` idiom into a cheaper unpack operation when the shuffle constant selects the low element pattern that `unpcklpd` can express directly.

## Important APIs/Data Structures
The only data type is `v2df`, a 128-bit vector of two doubles. The key API is `__builtin_ia32_shufpd(x, y, 1)`.

## Control Flow
Function `f` constructs vectors `x={-d,d}` and `y={-e,e}` and returns a shuffle with immediate `1`. GCC should recognize that this specific lane selection is equivalent to a concatenating unpack. The final directives assert that no `shufpd` instruction appears and exactly one `unpcklpd` does.

## Dependencies
It depends on SSE2 code generation through `-msse2 -mfpmath=sse` and on builtin lowering for `shufpd`.

## Integration Points
This is a peephole/combiner regression test for x86 vector instruction selection, ensuring backend canonicalization chooses the simpler instruction form.

## Risks
The test assumes a preferred instruction choice, not just correct semantics. Another valid lowering sequence could fail the scan despite being functionally correct.

## Test/Build Signals
Success means compile-only generation with no `shufpd` mnemonic and exactly one `unpcklpd`.
