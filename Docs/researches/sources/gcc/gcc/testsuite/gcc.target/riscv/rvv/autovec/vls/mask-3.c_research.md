# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/mask-3.c

## Purpose
This file validates mask-register XOR lowering for fixed-length RVV autovectorization. Together with `mask-1.c` and `mask-2.c`, it completes coverage of the basic boolean mask logic operations.

## Important APIs/Data Structures
The file uses `DEF_MASK_LOGIC` from `def.h` with operator `^`. It spans signed 8-, 16-, 32-, and 64-bit lane families across the same set of widths, but the final expected backend instruction is the mask-register opcode `vmxor.mm`.

## Control Flow
No explicit executable control flow is present. The file is compiled with optimized tree dumping and disabled schedulers, then the DejaGnu checks require `vmxor.mm` exactly 42 times, no `csrr`, and no duplicate width strings in the optimized dump.

## Dependencies
The visible dependencies are `def.h`, DejaGnu compile/dump directives, and the RVV backend chosen by the same flags as the other mask tests. The optimized dump is part of the contract here, so middle-end canonicalization behavior is directly under test.

## Integration Points
This file integrates with predicate computation, boolean vector lowering, and final RVV mask instruction selection for XOR. It provides a symmetric companion to the AND and OR mask tests and helps isolate opcode-specific regressions.

## Risks
The combination of exact opcode counts and dump-text absence checks makes this file susceptible to false failures from nonsemantic compiler changes. Debugging is also harder because the final count aggregates many widths into one number.

## Test/Build Signals
The build signal is a successful compile plus 42 `vmxor.mm` matches, zero `csrr` matches, and zero occurrences of the forbidden width-pair strings in the optimized dump.
