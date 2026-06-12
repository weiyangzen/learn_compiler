# Research: sources/cmake/Source/cmSourceGroupCommand.cxx

## Purpose
Implements the `source_group()` command, including legacy regex syntax and modern `TREE`/`PREFIX`/`FILES` forms.

## Important APIs/data structures
Important helpers are `parseArguments`, `checkArgumentsPreconditions`, `processTree`, `prepareFilesPathsForTree`, `rootIsPrefix`, and `addFilesToItsSourceGroups`. Parsed state is stored in a `std::map<std::string, std::vector<std::string>>`.

## Control flow
The command first handles the old two-argument regex form and the short `TREE <dir>` syntax. Otherwise it tokenizes arguments into option buckets, validates single-parameter options, and then either processes `TREE` mode or updates a named source group directly. `TREE` mode normalizes root and file paths, defaults to all non-generated source files if `FILES` is omitted, verifies the root is a prefix of every file, derives relative subgroup paths from file paths, creates nested source groups, and adds each full file path to the appropriate group.

## Dependencies
Uses `cmMakefile`, `cmSourceGroup`, `cmSourceFile`, `cmSourceFileLocation`, `cmSystemTools`, `cmStringAlgorithms`, and `cmext::contains`.

## Integration points
This command is the front door for populating the `cmSourceGroup` hierarchy later consumed by generators.

## Risks
The parser is hand-rolled and relies on expected-option recognition rather than a typed argument parser. `TREE` mode silently ignores directory entries in the provided file list and rejects files outside the root prefix. Generated source files are excluded from the default `TREE` file set.

## Test/build signals
Key verification areas are legacy syntax compatibility, single-argument option validation, root-prefix failures, automatic file discovery in `TREE` mode, and nested group creation from relative paths.
