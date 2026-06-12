# Research: sources/gcc/gcc/config/nvptx/gen-copyright.sh

## Purpose
This shell script prints the GCC copyright block in one of two generated-file styles used by NVPTX helper scripts: option-file comment style or C block-comment style.

## Important APIs/data structures
- Positional parameter `style`, accepting `opt` or `c`.
- A shell `case` dispatch validates the style.
- A here-document contains the canonical copyright text.
- A `while read line` loop reformats each line according to the selected style.

## Control flow
The script validates the requested style, streams the canonical text through a formatter loop, and optionally closes the C comment with `*/`. Unknown styles terminate with an error.

## Dependencies
- POSIX shell, `cat`, `read`, and standard output.

## Integration points
- Sourced by `gen-h.sh` and `gen-opt.sh` to avoid duplicating the copyright text formatter.
- Its output becomes part of generated read-only NVPTX source artifacts.

## Risks
- The script is used via shell sourcing, so changes to variable names or side effects can leak into callers.
- Formatting differences matter because generated files are checked into or compared during builds.

## Test/build signals
- Build signal is successful generation of correctly formatted headers/options files.
- A lightweight test is invoking the script for both `opt` and `c` and comparing the output shape.

