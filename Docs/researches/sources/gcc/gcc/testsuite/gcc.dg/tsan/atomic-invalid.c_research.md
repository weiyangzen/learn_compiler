# Research: sources/gcc/gcc/testsuite/gcc.dg/tsan/atomic-invalid.c

## Purpose
This file is a ThreadSanitizer front-end or instrumentation regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on pR middle-end/124827.

## Important APIs/data structures
Defined functions or entrypoints: `foo`, `main`. Important called APIs: `__atomic_compare_exchange_n`, `__atomic_load_n`, `__atomic_store_n`, `__atomic_clear`.

## Control flow
The primary definitions are `foo`, `main`. `main` is the harness entrypoint.

## Dependencies
Target gating is part of the contract via `sync_int_long`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. Front-end or warning integration matters because the testcase asserts specific diagnostics or the absence of bogus ones.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-fsanitize=thread -Winvalid-memory-model"`; `dg-require-effective-target`: `sync_int_long`; `dg-warning`: `"failure memory model 'memory_order_seq_cst' cannot be stronger"`, `"invalid failure memory"`, `"invalid memory model"`.
