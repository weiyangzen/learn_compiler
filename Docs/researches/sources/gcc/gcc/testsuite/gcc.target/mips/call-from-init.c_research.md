# Research: sources/gcc/gcc/testsuite/gcc.target/mips/call-from-init.c

## Purpose
Acts as a runtime regression test for the MIPS backend, checking call expansion, PIC call relocations, or tail-call lowering.

## Important APIs/Data Structures
Defined functions: `main`. Key file-scope objects or value carriers: `return`.

## Control Flow
The file is effectively a single-entry test centered on `main`.

## Dependencies
Harness dependencies: the exact `dg-options` backend configuration.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. The integration point is target runtime behavior observed through return codes, `abort`, or `assert`.

## Risks
Runtime tests can fail because environment or ABI issues as well as compiler bugs, especially with floating point, endianness, or library availability in play.

## Test/Build Signals
Option surface: `dg-options "-Wl,--section-start=.init=0x0FFF0000"`; `dg-options "-Wl,--section-start=.text=0x10000000"`; `dg-options "-mips32r2"`.
