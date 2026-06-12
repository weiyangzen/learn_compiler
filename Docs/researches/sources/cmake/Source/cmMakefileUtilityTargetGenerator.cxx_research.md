# Research: sources/cmake/Source/cmMakefileUtilityTargetGenerator.cxx

## Purpose
Implements makefile generation for utility and interface-style targets that do not produce compiled link outputs. It writes rules that primarily orchestrate custom commands, target dependencies, and clean/depend metadata.

## Important APIs/data structures
- Concrete class: `cmMakefileUtilityTargetGenerator`.
- Main method: `WriteRuleFiles`.
- Constructor changes inherited behavior by setting `CustomCommandDriver = OnUtility` and creating an `cmOSXBundleGenerator`.

## Control flow
- `WriteRuleFiles` creates the target rule file, writes a small utility-specific header, and ensures placeholder dependency files (`compiler_depend.make`, `compiler_depend.ts`) exist.
- It conditionally includes progress state, then delegates custom-command rule emission to `WriteTargetBuildRules`.
- It gathers dependencies from pre/post-build commands, appends actual custom commands, drives outputs from source-level custom commands, appends target dependencies, and adds the build file as a self-dependency.
- If nothing is present, it inserts the empty-rule hack dependency required by some make tools, then emits the target rule, driver rule, clean rule, and final dependency-generation rule.

## Dependencies
- Reuses the base class for custom-command generation, clean handling, and depend-rule emission.
- Depends on `cmGeneratedFileStream`, `cmLocalUnixMakefileGenerator3`, `cmGlobalUnixMakefileGenerator3`, and target metadata from `cmGeneratorTarget`.

## Integration points
- Selected by the base-class factory for `INTERFACE_LIBRARY` and `UTILITY` target types.
- Produces utility `build.make` files that allow generated outputs and target ordering to participate in the normal Unix Makefile workflow.

## Risks
- Utility targets can look empty, so the empty-rule hack behavior is significant for portability.
- Because rules are stored in pre/post-build commands instead of a compiled output, dependency omissions can silently break ordering rather than fail at link time.

## Test/build signals
- Good signals include generated placeholder dependency files, successful execution of pre/post-build custom commands, and correct upstream target ordering.
- Coverage should include an empty utility target, a utility target with generated outputs, and an interface library path selected through the same generator.
