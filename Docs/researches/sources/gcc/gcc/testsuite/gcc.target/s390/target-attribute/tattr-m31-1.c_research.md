# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-1.c

## Purpose
This file validates `s390` function-level overriding of the `arch` target option in 31-bit mode. It checks that `arch=z13` and `arch=z10` can be selected via both `__attribute__((target))` and `#pragma GCC target`, that repeated clauses use last-wins semantics, and that attribute settings override an active pragma when both are present.

## Important APIs/Data Structures
- `__attribute__((target ("arch=...")))` is the per-function override mechanism under test.
- `#pragma GCC target ("arch=...")` and `#pragma GCC reset_options` provide scoped, declaration-order option changes.
- `dg-options` establishes a broad baseline option set: `-m31 -march=z13 -mtune=z10` plus stack, floating-point, vector, HTM, and execution-model flags. The test confirms that only `arch` changes while all other debug markers stay constant.
- The source organizes functions into labeled groups: `fn_default_start`, attribute cases, pragma cases, pragma-plus-attribute cases, and `fn_default_end`.

## Control Flow
- The translation unit baseline is `arch=z13`, represented by assembler marker `ar7`.
- Attribute-only functions verify direct selection of `arch=z13`, `arch=z10`, and duplicate-key ordering (`arch=z10,arch=z13` versus `arch=z13,arch=z10`).
- Pragma-only sections apply `arch=z13` or `arch=z10`, then reset back to the command-line baseline after each block.
- Mixed sections put a pragma in scope and add an attribute on the function declaration to show that the function attribute is the final authority when it names `arch`.
- `fn_default_end` confirms that after all resets the original command-line state is restored.

## Dependencies
- DejaGnu harness directives: `dg-do assemble { target { ! lp64 } }`, `dg-require-effective-target target_attribute`, `dg-options`, and many `dg-final scan-assembler` assertions.
- GCC `s390` support for 31-bit code generation, target attribute parsing, pragma option stacks, and `-mdebug` marker emission.
- No includes or runtime support are required.

## Integration Points
- Acts as a backend regression test for option merging between command-line state, pragma state, and declaration attributes.
- Validates that only architecture changes across cases; markers for tune (`tu4`), stack size (`ss4096`), stack guard (`sg0`), branch cost (`bc2`), vector setting (`zv1`), and other defaults remain fixed.
- Covers both same-value combinations and conflicting-value combinations across attribute and pragma boundaries.

## Risks
- The test is coupled to backend debug marker encodings such as `ar7` for `z13` and `ar4` for `z10`; internal encoding changes can create false failures.
- Empty functions mean it does not verify emitted instruction selection, only recorded per-function option state.
- The broad baseline option list increases sensitivity to unrelated backend marker formatting changes.

## Test/Build Signals
- Baseline functions `fn_default_start` and `fn_default_end` should show `ar7`, `tu4`, `ss4096`, `bc2`, `hf1`, `vx0`, `ht1`, `ps1`, and related unchanged markers.
- `arch=z10` cases should flip only the architecture marker to `ar4`.
- Duplicate-setting tests confirm last-wins behavior: `arch=z10,arch=z13` ends at `ar7`, while `arch=z13,arch=z10` ends at `ar4`.
- The file is assemble-only in non-`lp64` environments because of `dg-do assemble { target { ! lp64 } }`.
