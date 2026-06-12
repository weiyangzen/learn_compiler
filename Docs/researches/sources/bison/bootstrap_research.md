# Research: sources/bison/bootstrap

## Purpose
Top-level entry point that parses CLI options, checks prerequisites, and orchestrates pull and generation phases.

## Important APIs/Data Structures
Named shell/Perl/Python entry points visible in this file include `usage()`.

## Control Flow
Parses top-level CLI switches such as `--pull`, `--gen`, `--copy`, `--no-git`, and gnulib directory overrides. Loads `bootstrap-funclib.sh`, checks prerequisites, optionally self-upgrades from gnulib, and exports gnulib location variables. Dispatches into `autopull` and/or `autogen` so the repository can fetch omitted assets and regenerate local build machinery.

## Dependencies
Depends directly on `bootstrap-funclib.sh` and the package `bootstrap.conf` conventions it loads.

## Integration Points
Bison bootstrap/build infrastructure.

## Risks
Risks are mostly operational: stale generated files, broken release packaging, drift in external tool assumptions, or scripts that silently stop updating the intended artifacts.

## Test/Build Signals
Build signal is mostly indirect: these scripts are validated by successful bootstrap/autogen flows rather than by embedded self-tests in this file.
