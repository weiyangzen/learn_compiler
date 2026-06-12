# Research: sources/coccinelle/scripts/coccicheck/bin/update_result_tree

## Purpose
Generates a result-tree workspace for running many `.cocci` checks over a target project, including per-check shell wrappers and a Makefile for batch execution.

## Important APIs/Data Structures
Important shell variables are `PREFIX`, `PROJECT`, `COCCI`, `RESULTS`, `SPFLAGS`, `SPATCH`, `SMPL`, and `PRJNAME`. Outputs are one generated `.sh` script per semantic patch plus a generated `Makefile`.

## Control Flow
The script resolves defaults from positional arguments, picks `spatch.opt` when available, discovers `.cocci` files under `$COCCI`, and loops over them to emit wrapper scripts that run `spatch` with extracted `// Options:` flags. It then synthesizes a Makefile whose `out` target depends on all generated `.out` files, and finally deletes dead symlinks and empty result directories.

## Dependencies
Depends on standard shell tools including `which`, `find`, `sed`, `basename`, `grep`, `cut`, `mkdir`, `chmod`, and `nice`, plus `spatch` or `spatch.opt`.

## Integration Points
This is part of the `coccicheck` workflow, bridging semantic patch collections to repeatable project-wide batch runs and collected outputs.

## Risks
The script uses unquoted shell expansions heavily, so paths with spaces or special characters are unsafe. It also cleans `find results/ ...` using a hard-coded path rather than `$RESULTS`, which can be surprising when a non-default results directory is used.

## Test/Build Signals
Useful signals are successful generation of per-pattern scripts and a working Makefile, plus a sample batch run against a small project.
