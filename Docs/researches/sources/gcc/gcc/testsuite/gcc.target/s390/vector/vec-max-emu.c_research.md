# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-max-emu.c

## Purpose
This file is a GCC testsuite runtime testcase named `vec-max-emu.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `run` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down ** my_max: ** vchlg %v[0-9]+,%v[0-9]+,%v[0-9]+ ** vceqg %v[0-9]+,%v[0-9]+,%v[0-9]+ ** vpdi %v[0-9]+,%v[0-9]+,%v[0-9]+,4 ** vchg %v[0-9]+,%v[0-9]+,%v[0-9]+ ** vn %v[0-9]+,%v[0-9]+,%v[0-9]+ ** vo %v[0-9]+,%v[0-9]+,%v[0-9]+ ** vrepg %v[0-9]+,%v[0-9]+,0 ** vsel %v[0-9]+,%v[0-9]+,%v[0-9]+,%v[0-9]+ ** br %r14. The concrete callable surface in the file is my_max, main. Scenario-shaping compiler options include -O3 -mzarch -march=z13 -save-temps -fno-stack-protector.

## Important APIs/data structures
- Function definitions in the file: my_max, main.
- Data-structure surface: typedefs v2di, v1ti, vector-oriented type tokens vector_size, v2di, v1ti.
- Direct include dependencies that provide the effective API: <assert.h>.
- GCC attributes participating in semantics or code generation: vector_size, noipa.
- Builtins exercised directly by the testcase: __builtin_s390_vec_max.

## Control flow
- Execution usually prepares a narrow set of inputs, invokes one or more helpers, and relies on explicit mismatches or abort-style behavior to make semantic failures visible.
- Raw source flow-shaping constructs include 2 `return` site(s).
- Final validation is partly delegated to scan directives such as \tvmxq\t, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are my_max, main.

## Dependencies
- DejaGNU action and target gating come from `dg-do run` with effective-target requirements int128.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13 -save-temps -fno-stack-protector.
- Source-level include dependencies: <assert.h>.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size, noipa.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially \tvmxq\t, which couples the testcase to target-specific instruction selection or optimization decisions.
- Builtins like __builtin_s390_vec_max form the direct bridge between C source and target-specific expand/lower logic.
- Attribute handling is part of the contract through vector_size, noipa.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit \tvmxq\t while missing nearby correctness or profitability issues.
- Runtime coverage is hand-picked and small, so it proves the listed value patterns rather than the full operand space.

## Test/build signals
- Primary harness mode: `dg-do run`.
- In-source build options: -O3 -mzarch -march=z13 -save-temps -fno-stack-protector.
- Effective-target gating: int128.
- Final scan directives recorded in comments: /* { dg-final { check-function-bodies "**" "" "" } } */, /* { dg-final { scan-assembler-not {\tvmxq\t} } } */.
