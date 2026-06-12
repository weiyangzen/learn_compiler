# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/xvfcmp-f.c

## Purpose
This wrapper is the single-precision counterpart to `xvfcmp-d.c`, checking LASX float compare lowering for many predicate variants.

## Important APIs/Data Structures
- Defines `F float`, `I int`, and `VL 32`.
- Includes `../lsx/vfcmp-f.c` for the actual function bodies, which were not inspected because they are outside the listed sources.
- Comment-embedded regexes describe the expected assembly for each compare helper.

## Control Flow
- After preprocessing, the included generic comparison functions are specialized for `float` lanes and 256-bit LASX vectors.
- DejaGnu matches each resulting function body against the specified LASX compare instruction pattern.

## Dependencies
- Shared included source `../lsx/vfcmp-f.c`.
- `-O2 -mlasx -fno-vect-cost-model`.

## Integration Points
- Complements the double-precision compare wrapper.
- Ensures the backend maps float comparison predicates to `xvfcmp.*.s` instructions correctly.

## Risks
- Almost all executable content is indirect via the include.
- Exact-body matching can fail for semantically equivalent backend changes.

## Test/Build Signals
- `check-function-bodies`.
- Expected mnemonics include `xvfcmp.ceq.s`, `xvfcmp.slt.s`, `xvfcmp.cult.s`, `xvfcmp.cun.s`, and others.
- Compile-only.
