# Research: sources/cmake/Source/cmSeparateArgumentsCommand.cxx

## Purpose
Implements `separate_arguments()`, covering legacy space splitting and newer Unix/Windows/native command-line parsing modes.

## Important APIs/data structures
Uses a local `Arguments` struct parsed by `cmArgumentParser`, `cmSystemTools` command-line split helpers, and `cmList` for reassembling semicolon lists.

## Control flow
With one argument, the command performs the historic behavior of replacing spaces in the variable’s current value with semicolons. Otherwise it parses options, validates mutual exclusivity and option dependencies, extracts the command string, and either resolves just the program component or fully tokenizes the command line according to Unix/Windows/native rules. When tokenization is used, it escapes semicolons inside arguments before writing the final list back to the makefile.

## Dependencies
Depends on `cmArgumentParser`, `cmExecutionStatus`, `cmMakefile`, `cmRange`, `cmList`, `cmSystemTools`, and `cmValue`.

## Integration points
This is a command-layer bridge between CMake-language argument handling and lower-level command-line parsing utilities used elsewhere in the project.

## Risks
The command has multiple modes with subtly different semantics, especially `PROGRAM` versus `PROGRAM SEPARATE_ARGS`. Semicolon escaping is critical because CMake lists use semicolons as separators, so regressions here can corrupt downstream argument interpretation.

## Test/build signals
The dense validation logic suggests tests should cover mutually exclusive parser modes, empty-command behavior, program resolution, Unix vs Windows parsing, and semicolon preservation.
