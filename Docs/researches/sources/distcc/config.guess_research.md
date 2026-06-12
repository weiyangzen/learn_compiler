# Research: sources/distcc/config.guess

## Purpose
`config.guess` is the standard GNU helper that guesses the current system’s canonical build/host triple for Autoconf.

## Important APIs/Data Structures
- Metadata variables `timestamp`, `usage`, `version`, and `help`.
- `set_cc_for_build` is a large shell fragment that finds a temporary directory and a usable C compiler for probing.
- Core detection inputs are `uname -m`, `uname -r`, `uname -s`, and `uname -v`.
- Large shell `case` statements map OS/CPU combinations to canonicalized triples.

## Control Flow
The script parses `--help`, `--version`, and `--time-stamp`, rejects extra args, captures uname fields, optionally compiles small probes to refine libc or ABI details, then executes a long platform-specific case analysis to print one canonical system name.

## Dependencies
- POSIX shell utilities such as `uname`, `sed`, `grep`, `mktemp`, and optionally a C compiler.
- GNU config script conventions maintained externally by the FSF.

## Integration Points
- Called by `configure`/Autoconf during system canonicalization.
- Its output influences the `host` triple seen later in `configure.ac`.

## Risks
- Generated third-party logic is large and hard to audit locally.
- Platform tables can become stale as new architectures or OS variants emerge.
- Temporary-file/compiler probing adds complexity and failure modes on locked-down systems.

## Test/Build Signals
The signal is whether `./configure` can determine a sensible canonical system type. Failures here usually stop bootstrap before project-specific checks begin.
