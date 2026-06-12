# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/mask-2.c

## Purpose
This file checks mask-register logical OR generation in the fixed-length RVV autovectorization path. Like the neighboring mask tests, it also ensures the optimized tree no longer exposes the duplicated width patterns that the source setup would otherwise suggest.

## Important APIs/Data Structures
The visible API is `DEF_MASK_LOGIC` from `def.h`, this time instantiated with the operator `|`. It covers the same signed integer lane families and width ladders as `mask-1.c`, but expects final mask operations to become `vmor.mm`.

## Control Flow
No handwritten runtime control appears in the source. The harness compiles with tree-dump generation and disabled schedulers, then checks for `vmor.mm` exactly 42 times, rejects `csrr`, and rejects the repeated width strings in the optimized dump.

## Dependencies
Dependencies visible in the file are `def.h`, DejaGnu test directives, RVV backend support, and `-fdump-tree-optimized`. The same compile options as `mask-1.c` are used to keep both middle-end and backend outputs stable enough for string scans.

## Integration Points
This file integrates with RVV mask lowering for logical OR specifically. It complements the AND and XOR files so the testsuite covers the full basic mask-logic trio with the same width matrix.

## Risks
The test is fragile to both backend opcode selection changes and middle-end dump-text changes. Because it asserts absence of multiple literal substrings, even harmless dump formatting adjustments could produce false negatives.

## Test/Build Signals
Compile-only success is defined by 42 `vmor.mm` matches, no `csrr`, and the absence of all listed duplicated-width strings in the optimized tree dump.
