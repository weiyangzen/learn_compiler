# Research: sources/gcc/contrib/warn_summary

## Purpose
This shell script summarizes warnings from GCC bootstrap logs. It can filter by bootstrap stage and by selected GCC subdirectories, then either pass through matching lines or print aggregate counts by file and warning type.

## Important APIs/data structures
The script is organized as shell functions: `longLineFilter`, `subdirectoryFilter`, `stageNfilter`, `warningFilter`, `keywordFilter`, and `srcdirFilter`. Important state comes from shell variables such as `stageN`, `filter`, `llf`, `pass`, `AWK`, and the temporary file path `tmpfile`.

## Control flow
Startup selects an awk implementation, parses options, validates the stage number, and then processes each input log file. The pipeline first narrows lines by bootstrap stage, then by directory filter, writes the intermediate stream to a temp file, and either passes data through or computes two summaries: warnings per source file and warnings grouped by normalized warning text. Cleanup is enforced with traps that remove the temporary file.

## Dependencies
It depends on standard Unix tools including `sed`, `grep`, `egrep`, `sort`, `uniq`, `wc`, `expr`, and some `awk` variant. Its filters also depend on specific bootstrap log phrasing such as `Bootstrapping the compiler`, `Building the C and C++ compiler`, and `stageN/`.

## Integration points
This is a maintainer workflow tool for analyzing bootstrap output after warning-flag experiments. The subdirectory options map directly to historically important GCC areas like `cp`, `fortran`, `ada`, `intl`, and `fixinc`.

## Risks
The parsing is text-fragile: if bootstrap log wording or directory layouts change, stage and subdirectory filters can silently miss data. The warning normalization in `keywordFilter` intentionally collapses variable names to `???`, which is useful for grouping but can merge distinct diagnostics into one bucket.

## Test/build signals
The practical signal is the reported warning count and ranked summaries. When `-pass` or `-wpass` output looks obviously empty for a known bootstrap log, it usually indicates a filter mismatch rather than a compiler suddenly becoming warning-free.
