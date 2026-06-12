# Research: sources/gcc/gcc/diagnostics/selftest-logical-locations.h

## Purpose
`selftest-logical-locations.h` declares a compact logical-location manager used only in diagnostics selftests. Its goal is to supply enough logical-location behavior for path and SARIF-oriented tests without pulling in full compiler symbol machinery.

## Important APIs/Data Structures
- `logical_locations::selftest::test_manager`: `manager` subclass specialized for tests.
- Virtual overrides: `dump`, `get_short_name`, `get_name_with_scope`, `get_internal_name`, `get_kind`, `get_name_for_path_output`, and `get_parent`.
- `logical_location_from_funcname(const char *)`: convenience API for converting a function name into a logical-location `key`.
- Nested `item`: stores the logical-location kind and backing name.
- `m_name_to_item_map`: intern table from function name to `item *`.

## Control Flow
- The interface is entirely behind `#if CHECKING_P`.
- Production-facing manager operations are reduced to direct lookups over the internal item table.
- `get_parent` is hardcoded to return an empty key, making the test model flat.

## Dependencies
- Includes `diagnostics/logical-locations.h`.
- Uses GCC hash-map support and `nofree_string_hash`.

## Integration Points
- Acts as the logical-location provider for `selftest-paths.h/.cc`.
- Its `manager` interface is compatible with path analysis and SARIF generation code that only needs naming/kind queries.

## Risks
- The flat namespace and function-only model can hide bugs that would appear with nested or non-function logical locations.
- Raw-pointer storage in the map requires disciplined destruction by the implementation.
- Because it only exists in checking builds, production code cannot depend on it.

## Test/Build Signals
- The file is test scaffolding and is explicitly compiled out of production with `CHECKING_P`.
- The presence of a dedicated selftest implementation in the paired `.cc` file is the main validation signal.
