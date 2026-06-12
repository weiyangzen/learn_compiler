# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/expect/exp-builddb-imped-all-multi.json

## Purpose
This JSON file is a golden expectation for CMake's exported build-database output in the `CXXModulesCompile` tests. It records the normalized translation-unit metadata that the harness expects after configure/build for `exp-builddb-imped-all-multi`.

## Important APIs/Data Structures
Important top-level fields are `version`, `revision`, and `sets`; the payload uses `translation-units`, `arguments`, `baseline-arguments`, `local-arguments`, `provides`, `requires`, `object`, `source`, and `work-directory`. Observed set names: use_import_interfaces@<CONFIG>, use_import_interfaces@<CONFIG_OTHER>, REGEX:CXXModules__export_build_database@synth_<HEX>@<CONFIG>, REGEX:CXXModules__export_build_database@synth_<HEX>@<CONFIG_OTHER>. Observed module edges: provides `importable`, requires `importable`.

## Control Flow
There is no executable control flow in the file; the harness loads it as immutable reference data and compares actual build-database JSON against this schema and content. The parsed payload contains 4 set(s) and 4 translation-unit record(s).

## Dependencies
Its direct dependency is the build-database checker scripts in the same test directory plus the generated `build_database*.json` artifacts produced by CMake. Referenced module names and placeholders tie it to sibling fixtures such as importable. It also depends on generator placeholders like `<CONFIG>` and `<BINARY_DIR>` being expanded consistently.

## Integration Points
This file integrates with `sources/cmake/Tests/RunCMake/CXXModulesCompile/expect` as one variant of the export-build-database assertions. Adjacent `*-check.cmake` scripts choose this snapshot based on generator mode, configuration layout, and whether imported module entries should exist.

## Risks
These snapshots are brittle by design: changes to compiler flag normalization, module BMI naming, depfile formatting, or generator-specific object paths will require coordinated updates. False negatives are possible when placeholders drift even if the underlying feature still works.

## Test/Build Signals
Test/build signal comes from successful JSON comparison rather than program execution. Parsed keys include arguments, baseline-arguments, family-name, importable, local-arguments, name, object, private, provides, requires. File size is 12194 bytes, which is consistent with a golden snapshot rather than source logic. Snapshot lead: {   "version": 1,   "revision": 0,   "sets": [     {
