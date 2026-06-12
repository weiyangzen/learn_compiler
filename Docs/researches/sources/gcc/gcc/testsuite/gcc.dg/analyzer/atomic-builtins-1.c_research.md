# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/atomic-builtins-1.c

## Purpose
This file is a GCC analyzer testsuite input focused on atomic builtin transfer functions, loads/stores, and fetch/update semantics across integer widths. It encodes the scenario through `test__atomic_exchange_on_int8`, `test__atomic_exchange_on_int16`, `test__atomic_exchange_on_int32`, `test__atomic_exchange_on_int64`, `test__atomic_exchange_on_int128`, `test__atomic_exchange_n_on_int8`, plus 49 more function(s). The expected signal is expressed through diagnostics such as `"TRUE"`; `"TRUE"`; `"TRUE"`; `"TRUE"`; `"TRUE"`.

## Important APIs/Data Structures
Defined functions: `test__atomic_exchange_on_int8`, `test__atomic_exchange_on_int16`, `test__atomic_exchange_on_int32`, `test__atomic_exchange_on_int64`, `test__atomic_exchange_on_int128`, `test__atomic_exchange_n_on_int8`, `test__atomic_exchange_n_on_int16`, `test__atomic_exchange_n_on_int32`, `test__atomic_exchange_n_on_int64`, `test__atomic_exchange_n_on_int128`, `test__atomic_exchange_1`, `test__atomic_exchange_2`, and 43 more. Notable called APIs/builtins: `__atomic_exchange`, `__analyzer_eval`, `__atomic_exchange_n`, `__atomic_exchange_1`, `__atomic_exchange_2`, `__atomic_exchange_4`, `__atomic_exchange_8`, `__atomic_exchange_16`, `__atomic_load`, `__atomic_load_n`, `__atomic_load_1`, `__atomic_load_2`, `__atomic_load_4`, `__atomic_load_8`, `__atomic_load_16`, `__atomic_store_n`, `__atomic_add_fetch`, `__atomic_sub_fetch`, and 8 more. Analyzer-only hooks: `__analyzer_eval`.

## Control Flow
The scenario is split across 55 defined functions, led by `test__atomic_exchange_on_int8`, `test__atomic_exchange_on_int16`, `test__atomic_exchange_on_int32`, `test__atomic_exchange_on_int64`, `test__atomic_exchange_on_int128`, `test__atomic_exchange_n_on_int8`, `test__atomic_exchange_n_on_int16`, `test__atomic_exchange_n_on_int32`, plus 47 more helpers.

## Dependencies
Includes: `stdint.h`, `analyzer-decls.h`. Quoted local/test headers are part of the file contract: `analyzer-decls.h`. Execution context is constrained by directives such as `dg-require-effective-target int128`; `dg-require-effective-target sync_char_short`; `dg-require-effective-target sync_int_long_stack`; `dg-require-effective-target sync_int_long`.

## Integration Points
Analyzer intrinsics in use: `__analyzer_eval`. DejaGnu expectations are attached inline through `dg-warning` directives. `analyzer-decls.h` supplies test-only analyzer hooks used to assert facts or dump internal state.

## Risks
The main risk is a subtle analyzer behavior change that alters path feasibility or symbolic values without producing a normal compile failure.

## Test/Build Signals
dg-require-effective-target: `int128`; `sync_char_short`; `sync_int_long_stack`; `sync_int_long`. dg-warning: `"TRUE"`; `"TRUE"`; `"TRUE"`; `"TRUE"`; `"TRUE"`.
