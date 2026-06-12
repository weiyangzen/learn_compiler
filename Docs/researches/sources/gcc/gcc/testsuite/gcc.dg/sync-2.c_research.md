# Research: sources/gcc/gcc/testsuite/gcc.dg/sync-2.c

## Purpose
This file is a GCC testsuite case for `sync-2.c` focused on legacy `__sync_*` atomic builtin handling. It is exercised through the `gcc.dg` DejaGnu harness as a `run` testcase. Top-level source comments describe the intent as Test functionality of the intrinsics for 'short' and 'char'.. It validates the older GCC atomic builtin family, including typing, return-value semantics, and code-generation or diagnostic expectations. The visible callable surface centers on abort, memcpy, memcmp, do_qi, do_hi, main. Compilation is shaped by options such as -ansi, -march=i486" { target { { i?86-*-* x86_64-*-*, -mcpu=v9" { target sparc*-*-*.

## Important APIs/data structures
- Functions declared or defined in the file: abort, memcpy, memcmp, do_qi, do_hi, main.
- `extern` contracts relied on by the testcase: abort, memcpy, memcmp.
- File-scope objects or declaration anchors: AI, init_qi, test_qi, AL, init_hi, test_hi.

## Control flow
Control enters through abort, memcpy, memcmp, do_qi, do_hi, main when the testcase needs executable code. Visible statement structure includes 30 `if`, 1 `return`. Runtime checks collapse failure handling into `abort`, so any wrong fold or transformation becomes an immediate harness failure. Because this is a run testcase, successful compilation is not enough; the produced binary must preserve the encoded semantic checks.

## Dependencies
The testcase expects external definitions or ABI contracts for abort, memcpy, memcmp. Compiler pipeline dependencies are selected with options such as -ansi, -march=i486" { target { { i?86-*-* x86_64-*-*, -mcpu=v9" { target sparc*-*-*. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes run. `dg-options` contributes -ansi, -march=i486" { target { { i?86-*-* x86_64-*-*, -mcpu=v9" { target sparc*-*-*. `dg-message` contributes note: '__sync_fetch_and_nand' changed semantics in GCC 4.4" "fetch_and_nand" { target *-*-*, note: '__sync_nand_and_fetch' changed semantics in GCC 4.4" "nand_and_fetch" { target *-*-*. `dg-require-effective-target` appears 1 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/sync-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. Target gating indicates environment or architecture sensitivity. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 106 source lines, 2982 bytes, 1 `dg-do` marker(s), 3 `dg-options` marker(s), 1 `dg-require-effective-target` marker(s), 2 `dg-message` marker(s), legacy `__sync_*` atomic builtin handling.
