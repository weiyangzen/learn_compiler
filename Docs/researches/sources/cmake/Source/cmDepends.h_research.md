# Research: sources/cmake/Source/cmDepends.h

## Purpose
Declares the abstract base class for dependency scanners used by Unix Makefile generators.

## Important APIs/Data Structures
- `cmDepends::DependencyMap` stores depender-to-dependee lists.
- Public lifecycle methods: `Write`, `Check`, `Clear`, `SetFileTimeCache`, and setters for generator, language, target directory, and verbosity.
- Protected virtual hooks: `WriteDependencies`, `CheckDependencies`, and `Finalize`.
- Shared state includes `LocalGenerator`, `Language`, `TargetDirectory`, `IncludePath`, and `FileTimeCache`.

## Control Flow
The class defines a template method pattern: the base class owns cache validation and high-level orchestration, while subclasses implement language-specific dependency generation and optional custom checking/finalization.

## Dependencies
Forward declares `cmFileTimeCache` and `cmLocalUnixMakefileGenerator3`, and uses standard streams, sets, maps, and vectors.

## Integration Points
All makefile dependency scanners plug into this interface. The `SetIncludePathFromLanguage` helper also ties the base class to `CMAKE_<LANG>_TARGET_INCLUDE_PATH` and `CMAKE_<LANG>_INCLUDE_PATH` conventions.

## Risks
Because the class stores mutable process state such as include paths and target directory, reuse across unrelated scans would require careful reinitialization. Subclasses that do not override the virtual hooks meaningfully will fail at runtime because the defaults are mostly placeholders.

## Test/Build Signals
The deleted copy operations signal that instances are intended to be stateful and non-copyable. Tests should focus on base-class orchestration together with subclass overrides.
