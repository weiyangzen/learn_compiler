# Research: sources/babeltrace/tests/bitfield/test-bitfield.cpp

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/bitfield/test-bitfield.cpp`
- Purpose: exhaustive Catch2 coverage for `bt_bitfield_write()`/`bt_bitfield_read()` across signed/unsigned values, varying start bit, field length, and backing storage unit (`char` through `long long`).
- Key symbols/config: `fct()` exists only to inspect generated write code in `objdump`; `TEST_LEN=128`; `fls_u32()`/`fls_u64()` compute minimum bit width; `check_result_impl()` emits detailed buffer dumps on mismatch; `run_test_*` functions split write/read and signed/unsigned cases.
- Dependencies/integration/risks: depends on `compat/bitfield.h` and Catch2; stresses sign-extension and cross-unit layout semantics rather than external I/O. Random tests use `srand(time(NULL)+i)`, so coverage varies by run; loops are very large, so failures are localized well but runtime is intentionally brute-force.
