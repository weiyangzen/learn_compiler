# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vsetvl_zve32-2.c

## Purpose
Checks that a fixed-size GNU vector copy on `zve32x_zvl128b` stays in `m1` mode rather than selecting an illegal or unintended `mf2` mode even when registers would appear large enough.

## Important APIs/Data Structures
- GNU vector typedef: `typedef unsigned int V2SI __attribute__((vector_size(8)))` with globals `v1` and `v2`.

## Control Flow
The file is one global vector copy function with no branches. A comment block embeds the exact expected body, making this a pure code-shape regression test for vector mode selection.

## Dependencies
- Headers: None in source; the file relies on type declarations, raw vector assignments, or implicit code generation.
- DejaGnu mode: compile }
- Primary compile options: -march=rv64g_zve32x_zvl128b -mabi=lp64d -O3

## Integration Points
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.
- Observes the RVV configuration path (`vsetvli`/`vsetivli` or `vsetvl` builtins), which is where extension restrictions and AVL choices surface.

## Risks
- Restricted-extension mode selection is fragile; choosing an illegal or suboptimal LMUL/SEW pair can introduce silent miscompiles or assembler failures only on narrower targets.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv64g_zve32x_zvl128b -mabi=lp64d -O3. Uses `check-function-bodies` to regex-match entire function bodies. Assembler/body signals: check-function-bodies "**" "".
