# Research: sources/gcc/gcc/testsuite/gcc.target/m68k/tls-dimode.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the m68k backend, verifying thread-local-storage lowering and relocation choice.

## Important APIs/Data Structures
Defined functions: `f`, `g`.

## Control Flow
Control is split across a small helper set: `f`, `g`.

## Dependencies
Harness dependencies: DejaGnu execution/compile mode selection, the exact `dg-options` backend configuration.

## Integration Points
The file integrates with the m68k backend through target-specific options, attributes, or expected assembler patterns.

## Risks
TLS tests are sensitive to ABI mode, PIC mode, and relocation syntax.

## Test/Build Signals
Execution mode: `dg-do compile`. Option surface: `dg-options "-w -O2"`.
