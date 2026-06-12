# Research: sources/gcc/contrib/dglib.pm

## Purpose
`dglib.pm` is a Perl helper library for DejaGNU log and summary parsing. In this subset it exports `parseLogFile` for structured extraction of tests, groups, diagnostics, and timing markers, plus `ispass` for pass/fail classification.

## Important APIs/Data Structures
The parser builds nested hashes and arrays representing `testgroup` hierarchies, `test` entries, diagnostics, compiler version strings, completeness flags, and optional timestamps. `mkGroupPath` creates or reuses nested group nodes, `parseLogFile` performs the main extraction, `splitTest` inserts a parsed test into a `testdiv` tree, and `ispass` defines pass-like results as `PASS`, `XFAIL`, or `KFAIL`.

## Control Flow
`parseLogFile` opens the log, initializes indexes, then scans line by line. It recognizes compiler banners, interrupted runs, gdb-specific parsing mode, start/end timestamps, `Running ...exp` harness paths, `Executing on ...` boundaries, summary lines, testcase completion markers, test result lines, and generic `ERROR`/`WARNING`/`NOTE` diagnostics. It merges multiphase compile/link/execute cases, creates pseudotests for basename-level aggregation, updates pass/fail detail fields, optionally records every line as attached diagnostics, and finally returns the assembled structure.

## Dependencies
The module uses `strict`, `warnings`, `Exporter`, `File::Basename`, and `POSIX qw(mktime)`. It is designed to be loaded by peer Perl tools in `contrib`, such as `compareSumTests3`.

## Integration Points
This module is the structural parser in GCC's older Perl-based test-result tooling. Consumers can request reduced-memory parsing with `diagnostics => 0` and can omit fully qualified names with `fullname => 0`, making it flexible for both analysis and presentation scripts.

## Risks
The parser encodes many GCC/DejaGNU-specific heuristics: gdb loose matching, gcov special cases, basename-derived pseudotests, and ad hoc suppression of some diagnostic severities. That makes it powerful but brittle if log formats drift. There is also an apparent typo in pseudotest fullname assignment (`$testindex{basetest}` instead of `$testindex{$basetest}`), which is worth noting as a likely latent bug in this listed version.

## Test/Build Signals
There is no local unit test file. Internal signals include the `incomplete` status transitions, timestamp extraction, compiler-version capture, and the breadth of recognized result kinds; successful downstream use depends on these parsed structures being coherent.
