# Research: sources/autoconf/m4/autobuild.m4

## Purpose

`autobuild.m4` provides a small configure-time reporting hook for Autobuild-oriented runs. Its job is to derive package metadata and emit standardized status notices during `configure`.

## Important APIs/data structures

- Public macro: `AB_INIT([MODE])`.
- Inputs come from standard package variables and environment-backed shell variables such as `PACKAGE_NAME`, `PACKAGE`, `PACKAGE_VERSION`, `VERSION`, `AB_PACKAGE`, and `AB_VERSION`.
- There are no persistent data structures beyond the derived shell variables `hostname` and `date`.

## Control flow

`AB_INIT` requires canonical build and host detection first. It then lazily initializes `AB_PACKAGE` and `AB_VERSION` if callers have not preset them, emits notices for package and revision, probes `hostname`, optionally prints the caller-supplied mode via `m4_if`, and finally computes a UTC timestamp with a fallback to plain `date` if the preferred format fails.

## Dependencies

- Autoconf macros: `AC_REQUIRE`, `AC_CANONICAL_BUILD`, `AC_CANONICAL_HOST`, `AC_MSG_NOTICE`.
- M4 conditional helper: `m4_if`.
- Host shell commands: `hostname`, `date`, and `TZ=UTC0`.

## Integration points

- Intended for inclusion from `configure.ac` or companion `.m4` files that want Autobuild-friendly logs.
- Reads package metadata already established by the surrounding Autoconf setup rather than computing it independently.
- Emits only notices; it does not `AC_SUBST` or define output files.

## Risks

- Output depends on external commands (`hostname`, `date`) and shell environment behavior.
- Timestamp formatting is only best-effort; fallback output is less structured.
- Since it is logging-oriented, downstream tooling may come to depend on exact message text even though the macro does not enforce a stable machine-readable interface.

## Test/build signals

- Successful execution produces `AC_MSG_NOTICE` lines for package, revision, hostname, mode, and timestamp, which are the main observable build signals.
- Failure modes are indirect: missing canonicalization prerequisites or unavailable shell commands degrade output rather than defining explicit cache values or tests.
