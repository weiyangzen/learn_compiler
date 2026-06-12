# Research: sources/gcc/gcc/testsuite/gcc.dg/system-binary-constants-1.h

## Purpose
This file is a GCC testsuite case for `system-binary-constants-1.h` focused on system-header literal parsing. It is exercised through the `gcc.dg` DejaGnu harness using inline directives in the source. It uses system-header wrappers to verify tokenization and diagnostics for alternate integer literal spellings when warnings should be suppressed or redirected.

## Important APIs/data structures
- Macro definitions that shape generated variants or assertions: BINARY_INT_CONSTANT_IN_SYSTEM_HEADER.
- Pragmas participating in the contract: GCC system_header.

## Control flow
There is little or no executable surface; the testcase mainly exercises parsing, declaration handling, or post-compile artifact checks. Statement-level control flow is intentionally shallow.

## Dependencies
Preprocessor dependencies are encoded through local macros such as BINARY_INT_CONSTANT_IN_SYSTEM_HEADER. Pragma handling matters through GCC system_header. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
The source path `sources/gcc/gcc/testsuite/gcc.dg/system-binary-constants-1.h` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 3 source lines, 79 bytes, macro fixture coverage, pragma coverage, system-header literal parsing.
