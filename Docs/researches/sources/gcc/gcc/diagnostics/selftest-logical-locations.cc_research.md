# Research: sources/gcc/gcc/diagnostics/selftest-logical-locations.cc

## Purpose
`selftest-logical-locations.cc` implements a minimal logical-location manager used by diagnostics selftests. It creates stable function-like logical locations from names and verifies the manager contract with a local selftest.

## Important APIs/Data Structures
- `logical_locations::selftest::test_manager`: concrete subclass of `logical_locations::manager`.
- `item`: small heap-allocated record holding `kind` and `name`.
- `m_name_to_item_map`: name-to-item hash map that interns function names.
- Query methods: `get_short_name`, `get_name_with_scope`, `get_internal_name`, `get_kind`, and `get_name_for_path_output`.
- `logical_location_from_funcname`: public constructor-like lookup returning a `key`.
- `selftest_logical_locations_cc_tests()`: local selftest entry point.

## Control Flow
- Under `CHECKING_P`, the manager lazily interns names in `item_from_funcname`.
- Repeated lookups return the same stored `item` via the hash map; new names allocate a fresh `item(kind::function, funcname)`.
- Destructor walks the map and frees all items.
- The selftest checks null handling, distinct keys for distinct names, and correct short-name round trips.

## Dependencies
- Includes `selftest.h`, `diagnostics/dumping.h`, and the paired header.
- Depends on `logical_locations::key` pointer-casting helpers and GCC hash-map utilities.

## Integration Points
- Used by `selftest-paths.cc` to give synthetic events logical locations without depending on `tree` or front-end symbols.
- Provides exactly the logical-location queries that SARIF/path formatting layers expect from a manager implementation.

## Risks
- Keys are thin wrappers around raw `item *`; correctness depends on object lifetime matching the manager lifetime.
- The implementation only models function logical locations and reports no parent relationships, so it is intentionally incomplete relative to production managers.
- Because names are borrowed as `const char *`, test inputs must remain valid for the manager lifetime.

## Test/Build Signals
- Contains its own explicit selftest routine.
- Entire implementation is `CHECKING_P`-guarded, so coverage exists only in checking builds.
