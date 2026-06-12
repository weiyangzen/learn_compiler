# Research: sources/gcc/gcc/analyzer/analyzer-selftests.h

## Purpose
This header declares the analyzer selftest entrypoints and a small helper for constructing global declarations in tests.

## Important APIs/Data Structures
- `build_global_decl(const char *name, tree type)`
- `run_analyzer_selftests()`
- Per-source-family test entrypoints such as:
  - `analyzer_constraint_manager_cc_tests()`
  - `analyzer_program_state_cc_tests()`
  - `analyzer_region_model_cc_tests()`
  - `analyzer_sm_file_cc_tests()`
  - `analyzer_store_cc_tests()`

## Control Flow
- No executable control flow is defined in the header.
- Consumers include this header in checking builds and call `run_analyzer_selftests`, which the `.cc` file expands into concrete test execution.

## Dependencies
- Declared only under `CHECKING_P`.
- Uses GCC `tree` in the helper signature.

## Integration Points
- Acts as the single declaration hub for analyzer selftests spread across many implementation files.
- Keeps test-family naming consistent and discoverable for the centralized runner.

## Risks
- Manual declaration list must stay in sync with implementation files.
- Because this is gated by `CHECKING_P`, test-only symbols are unavailable in normal production builds by design.

## Test/Build Signals
- The presence of this header in a build implies checking-mode support for analyzer selftests.
- Missing implementations for declared test families would surface as link failures in checking builds.
