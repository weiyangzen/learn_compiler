# Research: sources/cmake/Source/cmFindLibraryCommand.cxx

## Purpose
This file implements the concrete `find_library` command, including architecture-suffixed path expansion, framework search, library-name regex matching, case-sensitivity handling, OpenBSD version preference, and final result storage.

## Important APIs/Data Structures
- `InitialPass` configures the command as a library search, parses arguments, initializes debug state, optionally expands architecture-specific paths, performs the search, and stores the result.
- `AddArchitecturePaths` and `AddArchitecturePath` rewrite candidate directories to prefer `lib32`, `lib64`, `libx32`, or custom-suffix variants when appropriate.
- `cmFindLibraryHelper` builds prefix/suffix regexes from `CMAKE_FIND_LIBRARY_PREFIXES` and `CMAKE_FIND_LIBRARY_SUFFIXES`, tracks candidate `Name` regex objects, scans directory contents, and records the best match.
- `FindLibrary` coordinates framework-first/normal/framework-last policy.
- Search modes split into `FindNormalLibraryNamesPerDir`, `FindNormalLibraryDirsPerName`, `FindFrameworkLibraryNamesPerDir`, and `FindFrameworkLibraryDirsPerName`.

## Control Flow
`InitialPass` first delegates all general parsing to `cmFindBase`, then returns early if the variable is already found. Otherwise it may expand search paths according to platform width or `CMAKE_FIND_LIBRARY_CUSTOM_LIB_SUFFIX`, searches frameworks if enabled, falls back to normal library search if allowed, and stores the discovered path or a `NOTFOUND` result. The normal library search either iterates names inside each directory or directories inside each name, depending on `NamesPerDir`. Within one directory, `cmFindLibraryHelper` first tries the raw provided name when it already includes a valid suffix, then scans directory contents and picks the best match by prefix order, suffix order, and OpenBSD version components.

## Dependencies
This file depends on `cmFindBase` behavior for parsing and path preparation, on `cmGlobalGenerator` directory-content caching, on `cmsys::RegularExpression` for matching candidate file names, on `cmSystemTools` for filesystem queries and normalization, and on global properties such as `FIND_LIBRARY_USE_LIB64_PATHS`.

## Integration Points
It integrates directly with CMake variables `CMAKE_FIND_LIBRARY_PREFIXES`, `CMAKE_FIND_LIBRARY_SUFFIXES`, `CMAKE_FIND_LIBRARY_CUSTOM_LIB_SUFFIX`, and platform-width globals. The debug helper feeds `cmFindBaseDebugState`, and the command itself is exposed through the free function `cmFindLibrary`.

## Risks
The search surface is broad and platform-specific. Architecture-path insertion can duplicate or reorder candidates if symlink detection regresses. Case-sensitivity depends on `cmSystemTools::GetDirCase`, OpenBSD version parsing depends on regex group ordering, and directory-content scanning uses the generator's cached view of the filesystem. Framework search short-circuits normal library search depending on current policy flags, so ordering bugs would change externally visible results.

## Test/Build Signals
Strong coverage is needed for prefix/suffix defaults, raw-name versus regex-name matching, names-per-dir versus dirs-per-name traversal, architecture-suffix expansion, framework-only/first/last behavior, validator rejection, and OpenBSD version preference. Build sensitivity is high because default prefixes/suffixes differ across Windows, Apple, HP-UX, and generic Unix.
