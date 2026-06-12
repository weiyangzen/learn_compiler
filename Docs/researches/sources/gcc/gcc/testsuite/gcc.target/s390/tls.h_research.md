# Research: sources/gcc/gcc/testsuite/gcc.target/s390/tls.h

## Purpose
This file is a GCC s390 testsuite header fixture named `tls.h` under `sources/gcc/gcc/testsuite/gcc.target/s390`. It is meant to be included by sibling wrappers so one shared fixture can be rebuilt under several vectorization or ABI modes. It exists to lock down shared TLS declarations and accessors used to probe s390 TLS model selection. The visible callable surface is setfoo, setfoostatic.

## Important APIs/data structures
- Function definitions in the file: setfoo, setfoostatic.
- File-scope objects, TLS variables, or fixtures: foo, foostatic.

## Control flow
- The header contributes shared declarations, loops, or helper macros; includers supply the actual harness mode and scan expectations.
- Raw source flow-shaping constructs include 2 `return` site(s).
- Named entry points participating directly in this flow are setfoo, setfoostatic.

## Dependencies
- This helper header has no standalone harness mode; target gating and runtime requirements are inherited from includers.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so assembler fragments, dump patterns, or runtime aborts become the pass/fail interface.
- As a shared header, its integration surface is primarily textual inclusion into multiple wrappers that vary optimization or vector-length settings.

## Risks
- Compile-only coverage is intentionally narrow, so runtime ABI, NaN, aliasing, or edge-value bugs can stay invisible if the expected pattern still appears.
- As a shared header fixture, one edit can fan out into many sibling failures while the header itself provides no standalone signal.

## Test/build signals
- This helper header has no direct harness mode; build signals appear only when including testcases compile or run.
- The main success signal is successful compilation, linking, or execution under the requested s390 options, with little extra post-processing.
