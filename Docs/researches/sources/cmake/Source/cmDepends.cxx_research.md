# Research: sources/cmake/Source/cmDepends.cxx

## Purpose
Implements the base dependency-scanning workflow for Makefile-style generators. It coordinates reading source/object pairs from the makefile, checking cached dependency state, clearing stale outputs, and delegating language-specific scanning to subclasses.

## Important APIs/Data Structures
- Constructor stores `cmLocalUnixMakefileGenerator3*` and target directory.
- `Write`, `Check`, `Clear`, `Finalize`, `WriteDependencies`, `CheckDependencies`, and `SetIncludePathFromLanguage`.
- `DependencyMap` maps dependees by depender path.
- Uses `cmFileTimeCache` to compare timestamps and invalidate stale dependency information.

## Control Flow
`Write` reads `CMAKE_DEPENDS_CHECK_<LANG>` pairs, groups them by object file, and invokes the virtual `WriteDependencies` per group before `Finalize`. `Check` opens the internal dependency file and either preserves valid dependency maps or clears/removes stale outputs. The default `CheckDependencies` parser reads a custom internal file format where non-indented lines are dependers and indented lines are dependees.

## Dependencies
Depends on file-time utilities, generated-file output, `cmList`, `cmMakefile`, `cmLocalUnixMakefileGenerator3`, `cmSystemTools`, and string helpers.

## Integration Points
Language scanners such as C, Fortran, and Java derive from this class. Makefile generator code can reuse the common cache-validation path while specializing source parsing and emitted dependency rules.

## Risks
Timestamp-based invalidation can miss edge cases involving clock skew or generated files with unusual update behavior. The parser removes dependees and dep files aggressively once regeneration is required, so malformed internal files trigger a full rescan.

## Test/Build Signals
This file is central for incremental-build correctness. Signals include verbose diagnostic messages for stale inputs, explicit file removal on invalidation, and virtual hooks that should be covered by language-specific tests.
