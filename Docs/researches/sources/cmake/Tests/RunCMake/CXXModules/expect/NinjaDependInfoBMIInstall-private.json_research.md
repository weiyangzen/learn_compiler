# Research: sources/cmake/Tests/RunCMake/CXXModules/expect/NinjaDependInfoBMIInstall-private.json

## Purpose
File facts: extension `.json`, 65 lines, 2262 characters, located under `sources/cmake/Tests/RunCMake/CXXModules/expect`.
- Stores expected JSON structure for the `NinjaDependInfoBMIInstall-private` assertion path so a check script can compare actual generated metadata against this canonical fixture.

## Important APIs/Data Structures
- Important JSON keys: bmi-installation, destination, message-level, permissions, script-location, compiler-id, compiler-frontend-variant, compiler-simulate-id, config, cxx-modules, CMakeFiles/ninja-bmi-install-private.dir<CONFIG_DIR>/sources/module-internal-part.cxx<OBJEXT>, bmi-only.
- Top-level data layout: bmi-installation=dict, compiler-id=str, compiler-frontend-variant=str, compiler-simulate-id=str, config=str, cxx-modules=dict, database-info=NoneType, dir-cur-bld=str.

## Control Flow
- There is no runtime control flow inside the file; the surrounding check script loads it wholesale and walks it recursively against actual JSON output.

## Dependencies
- Its closest dependencies are sibling scripts that name or load it, including sources/cmake/Tests/RunCMake/CXXModules/sources/module-internal-part.cxx, sources/cmake/Tests/RunCMake/CXXModules/sources/module-part.cxx, sources/cmake/Tests/RunCMake/CXXModules/sources/module.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/deep-chain/e.cxx.

## Integration Points
- Integrates directly with JSON assertion helpers that expand placeholders for config, paths, and compiler-specific details before comparison.

## Risks
- Schema drift is the main risk: even small key or path changes can break consumers or sibling expected-output checks.
- Path placeholders and config-dependent values can become stale when generator layout or compiler frontend conventions change.

## Test/Build Signals
- Acts as the golden comparison target for build-database or depend-info tests; mismatches become explicit assertion failures.
