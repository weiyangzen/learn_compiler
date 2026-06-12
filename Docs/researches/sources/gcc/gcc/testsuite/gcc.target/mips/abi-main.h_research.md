# Research: sources/gcc/gcc/testsuite/gcc.target/mips/abi-main.h

## Purpose
Provides the shared ABI conformance payload used by the MIPS ABI selector wrappers in this manifest. It declares representative scalar objects, address-taking helpers, copy operations, sibling-call sites, and a nested-function case so each wrapper file can verify ABI-specific data layout, relocation handling, and call lowering under its chosen `-mabi`/`-mlong`/PIC combination.

## Important APIs/Data Structures
Macros: `FOR_EACH_SCALAR`, `EXTERN`, `STATIC`, `COMMON`, `GETADDR`, `COPY`. Defined functions: `FOR_EACH_SCALAR`, `sibcall1`, `sibcall2`, `sibcall3`, `nested`, `sub`. Externally provided functions/symbols consumed here: `foo`, `bar`. Key file-scope objects or value carriers: `SUFFIX`, `return`.

## Control Flow
Control flows through generated helpers rather than one hand-written algorithm. The `FOR_EACH_SCALAR` macros emit declarations and address-selection helpers, `copy` performs one assignment per scalar category, `sibcall1`/`sibcall2`/`sibcall3` exercise call and sibling-call paths, and `nested` creates a nested function before passing it to `bar`.

## Dependencies
The file depends primarily on GCC's testsuite harness and the selected target backend; there are no additional in-scope project dependencies.

## Integration Points
Every `abi-*.c` wrapper in this manifest includes this header and contributes only option selection. The real coverage comes from compiling this shared body under many ABI and `long`-size combinations, so changes here fan out across the whole MIPS ABI family. Extern declarations tie the file to linker-visible symbols or sibling translation units that complete the scenario.

## Risks
The dominant risk is backend-output drift: these tests are intentionally tiny, so equivalent code-generation changes can require expectation updates.

## Test/Build Signals
The primary build signal is whether GCC accepts the source under the encoded target options without unexpected diagnostics.
