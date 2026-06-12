# Research: sources/flex/tests/options.cn

## Purpose
This shell script tests flex command-line parsing for grouped no-op options `-c` and `-n`. Its role is to ensure those historical switches are accepted together without affecting output generation fatally.

## Important APIs / Data Structures
The important interface is the shell invocation `echo %% | $1 -cn -o /dev/null`, where `$1` is expected to be the flex executable under test. There are no custom data structures.

## Control Flow
The script writes a minimal scanner body `%%` to standard input and pipes it into the provided flex binary with grouped options `-cn` and output redirected to `/dev/null`. If flex accepts the invocation, the script exits successfully under normal shell semantics.

## Dependencies
It depends on `/bin/sh`, a supplied flex executable path as `$1`, and the presence of `/dev/null`.

## Integration Points
This file belongs to the command-line test layer rather than scanner-runtime tests. It validates option handling in the flex frontend before any generated code is compiled.

## Risks
The script is tiny and only checks one grouped-option combination. It does not inspect generated output or stderr, so subtle warning regressions could go unnoticed.

## Test / Build Signals
The key signal is flex exiting successfully when invoked as `$1 -cn -o /dev/null` on a minimal scanner from stdin. A nonzero exit indicates option parsing or frontend regression.
