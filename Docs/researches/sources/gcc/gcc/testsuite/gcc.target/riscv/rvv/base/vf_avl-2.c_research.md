# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vf_avl-2.c

## Purpose
Checks fixed-AVL recognition in a loop with 4-lane and 1-lane vectorizable patterns, expecting only `vsetivli` forms and no dynamic `vsetvli`.

## Important APIs/Data Structures
- The file has no custom runtime data structures; its value is in the RVV types, builtins, and testsuite directives named in the source.

## Control Flow
The main body is a single loop. The vectorizer is expected to discover a consistent AVL pattern from the scalar loop shape and to choose the specific `vseti?vli` form encoded in the DejaGnu checks.

## Dependencies
- Headers: None in source; the file relies on type declarations, raw vector assignments, or implicit code generation.
- DejaGnu mode: compile }
- Primary compile options: -O3 -march=rv64gcv -mabi=lp64d -mrvv-vector-bits=zvl

## Integration Points
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.
- Observes the RVV configuration path (`vsetvli`/`vsetivli` or `vsetvl` builtins), which is where extension restrictions and AVL choices surface.

## Risks
- The test is code-shape oriented, so backend pattern renaming, instruction selection drift, or front-end builtin rule changes are the main failure modes.

## Test/Build Signals
Compile mode: compile }. Target/options: -O3 -march=rv64gcv -mabi=lp64d -mrvv-vector-bits=zvl. Assembler/body signals: scan-assembler-times {vsetivli\s+zero,\s*4,\s*e32,\s*m1,\s*t[au],\s*m[au]; scan-assembler-times {vsetivli\s+zero,\s*1,\s*e32,\s*m1,\s*t[au],\s*m[au]; scan-assembler-times {vsetivli; scan-assembler-not {vsetvli.
