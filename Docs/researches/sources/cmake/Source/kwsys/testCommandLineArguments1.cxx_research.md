# Research: sources/cmake/Source/kwsys/testCommandLineArguments1.cxx

## Purpose
`testCommandLineArguments1.cxx` is a focused regression test for `kwsys::CommandLineArguments` support for unused-argument retention and recovery.

## Important APIs/Data Structures
It exercises `Initialize`, `AddArgument`, `AddBooleanArgument`, `StoreUnusedArguments`, `Parse`, `GetUnusedArguments`, and `DeleteRemainingArguments`. The parsed values are stored in `int`, `char*`, and `std::string`, while unused arguments are returned as a new `argc/argv` pair.

## Control Flow
The test configures three known options, enables unused-argument storage, parses the CLI, validates the parsed values, fetches the unused arguments, compares them to a fixed expected sequence, then deletes the returned argument array.

## Dependencies
The file depends on `kwsysPrivate.h`, `CommandLineArguments.hxx`, standard I/O, vectors, `assert`, and `strcmp`.

## Integration Points
This test complements `testCommandLineArguments.cxx` by checking a different parser mode: preserving unknown arguments for later forwarding. It relies on the parser’s ownership contract for both allocated string values and the unused-argument array.

## Risks
The returned unused-argument ordering is part of the behavioral contract here. Any parser refactor that drops the executable placeholder, reorders unknown tokens, or changes memory ownership would break this test.

## Test/Build Signals
The executable returns non-zero on parse failure, incorrect parsed values, incorrect unused-argument count or order, or ownership mistakes severe enough to crash. The explicit diagnostic output makes failures easy to localize.
