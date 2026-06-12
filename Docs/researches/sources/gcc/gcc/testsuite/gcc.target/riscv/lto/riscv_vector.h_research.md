# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/lto/riscv_vector.h

## Purpose
This header is a local wrapper used by the adjacent LTO regression tests. It forces GCC to use `stdint-gcc.h` before `riscv_vector.h`, isolating the tests from host C library headers and multilib layout issues.

## Important APIs/Data Structures
The file exposes a very small code surface. headers: `stdint-gcc.h`. The include order itself is the essential API contract because the wrapper changes which `stdint` provider the downstream vector header sees.

## Control Flow
Preprocessor conditionals run first and act as hard gates: any unexpected macro configuration turns into an immediate compile/preprocess failure via `#error`.

## Dependencies
This file depends on the GCC testsuite harness and on target-specific command-line settings embedded in the source. headers: `stdint-gcc.h`.

## Integration Points
The integration point spans translation units: the wrapper header, vector builtins, and the final LTO link all have to agree on ABI and code-model settings.

## Risks
Cross-TU tests are vulnerable to subtle ABI, multilib, and header-include differences that do not show up in single-file compilation.

## Test/Build Signals
The file has no extra post-processing scans beyond ordinary compile success.
