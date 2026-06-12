# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/location-overflow-test-2.c

## Purpose
This test covers the intermediate overflow mode where source locations exceed `LINE_MAP_MAX_LOCATION_WITH_PACKED_RANGES` but still retain columns. It checks that GCC falls back from packed ranges to ad-hoc ranges while preserving column numbers and range-based diagnostics.

## Important APIs/Data Structures
The external dependency is again `location_overflow_plugin`, now given `0x50000001` to cross the packed-range threshold only. The source itself uses an unknown type error and a misleading-indentation example whose caret ranges are asserted in multiline expected output.

## Control Flow
Compilation should first produce an unknown-type error at column 8, proving columns still exist. The misleading-indentation statement should then warn normally, and the emitted caret/range display should show separate highlights for the suspicious trailing statement and the controlling `if`.

## Dependencies
The file depends on the plugin and on `-fdiagnostics-show-caret`, `-Wmisleading-indentation`, and `-Wall`. There are no local helper headers.

## Integration Points
This is an integration test between the plugin’s line-table manipulation and GCC’s text diagnostic renderer. The plugin also installs a finalizer assertion for ad-hoc locations, and this source provides the diagnostics that drive that code path.

## Risks
The expected multiline caret output is brittle to formatting changes. Any adjustment to diagnostic rendering, column numbering, or range highlighting can require updates even if the underlying overflow handling remains correct.

## Test/Build Signals
The source should compile far enough to emit the unknown-type error and a misleading-indentation warning with preserved columns and ranges. The `dg-begin-multiline-output` blocks and `dg-warning` are the key oracle.

