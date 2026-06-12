# Research: sources/automake/lib/Automake/Version.pm

## Purpose
Parses and compares Automake version strings, including historical suffix conventions and the newer all-numeric pretest format introduced in 2024.

## Important APIs/Data Structures
The public functions are `split`, `compare`, and `check`. Version tuples are normalized into `(MAJOR, MINOR, MICRO, ALPHA, FORK)`.

## Control Flow
`split` matches three syntax families: legacy `-pN[a-z]`, traditional `MAJOR.MINOR[.MICRO][a-z][-FORK]`, and new `MAJOR.MINOR.MICRO.ALPHA[-FORK]`. `compare` orders major/minor/micro numerically, then alpha and fork lexicographically. `check` parses the running version and required version, rejects malformed tuples through `prog_error`, enforces exact fork matching when a required version names a fork, and otherwise returns failure when the running version sorts below the requirement.

## Dependencies
Uses `Automake::ChannelDefs` for `prog_error` and references channel definitions for version-related errors.

## Integration Points
`Automake::Options` calls `Automake::Version::check` when an option token looks like a version requirement. This module is distributed through `sources/automake/lib/Automake/local.mk`.

## Risks
The accepted version regexes must stay aligned with version syntax recognized elsewhere, especially in `Options.pm`; the file comments call out that duplication explicitly. Fork comparison is mostly ignored except for exact required-fork matching, so downstream callers must not assume richer branch ordering semantics.

## Test/Build Signals
The POD documents the 2024 format transition and provides concrete examples like `1.4g`, `1.4-p3a`, and `1.17.0.91`, which act as compatibility targets. Packaging as a distributed Perl module indicates it is part of runtime option validation.
