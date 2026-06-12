# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/location-overflow-test-1.c

## Purpose
This testcase verifies diagnostic degradation behavior when source locations have overflowed beyond `LINE_MAP_MAX_LOCATION_WITH_COLS`. Under that condition GCC should suppress column-sensitive diagnostics like `-Wmisleading-indentation` and print column-less locations without crashing.

## Important APIs/Data Structures
The file itself is minimal C code plus DejaGnu directives. The important external component is `location_overflow_plugin`, passed an argument value of `0x60000001` to force the compiler into the no-column mode. The source uses a deliberately unknown type and misleading indentation to provoke diagnostics.

## Control Flow
Compilation first hits `extern unknown_type test;`, which should confirm the location format has degraded to `-:unknown type name`. The two functions then contain misleading indentation; the first occurrence should emit a one-time note that the warning is disabled from that point, and the second should not repeat the `sorry`-style message.

## Dependencies
The test depends on the companion plugin `location_overflow_plugin.cc` and GCC warning machinery for `-Wmisleading-indentation`. It uses no headers or runtime code beyond standard parsing.

## Integration Points
Integration is entirely through command-line options and `dg-error`/`dg-message` expectations. The plugin modifies the line-table state at preprocess time, and this source confirms user-visible diagnostics follow the intended fallback path.

## Risks
Because the expected output includes exact degraded location formatting and one-time suppression behavior, any change in diagnostic wording or warning policy can break the test. It also assumes the plugin argument remains mapped to the no-column threshold.

## Test/Build Signals
Compile-only signals are an error text without a column number, one note saying misleading-indentation is disabled, and absence of a repeated `sorry` message in the second function. No runtime execution occurs.

