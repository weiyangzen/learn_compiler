# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/shrink_wrap_symbol_ref_1.c

## Purpose
- AArch64 target-specific test coverage for `shrink_wrap_symbol_ref_1.c`. It centers on top-level functions `assemble_string`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `assemble_string`
- Referenced external or forward-declared functions: `default_elf_asm_output_ascii`

## Control Flow
- Function flow is mostly straight-line with 1 conditional branch, 1 explicit loop; test success is determined by compile results or emitted code shape rather than rich runtime state.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O2 -fdump-rtl-pro_and_epilogue" }`
- Referenced call targets or helper APIs: `default_elf_asm_output_ascii`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2 -fdump-rtl-pro_and_epilogue" }`; `{ dg-final { scan-rtl-dump "Performing shrink-wrapping" "pro_and_epilogue" } }`
- Post-build validation relies on: `{ dg-final { scan-rtl-dump "Performing shrink-wrapping" "pro_and_epilogue" } }`
