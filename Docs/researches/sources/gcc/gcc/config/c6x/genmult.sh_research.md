# Research: sources/gcc/gcc/config/c6x/genmult.sh

## Purpose
This shell script generates `c6x-mult.md` from `c6x-mult.md.in`. Its job is to expand one template into two machine-description variants: normal multiply patterns and “real” multiply/shadow patterns used by the delayed-operation machinery.

## Important APIs/Data Structures
The interface is command-line based: the script accepts the input template path as `$1` and writes generated machine-description text to stdout. Its substantive “APIs” are the two `sed` transformation pipelines, which replace placeholders such as `_VARIANT_`, `_SET_`, `_DESTOPERAND_`, `_A_`, `_B_`, and `_MOD._`.

## Control Flow
The script prints a generated-file banner, then runs two sequential `sed` passes over the same input. The first emits ordinary multiply patterns by erasing variant placeholders and mapping the template to normal RTL forms. The second emits `_real` variants that use `unspec` and `UNSPEC_REAL_MULT`, switch destination predicates to constants, and adjust mode placeholders for the shadow forms used later by `c6x.cc`.

## Dependencies
It depends on the placeholder grammar embedded in `c6x-mult.md.in` and on the target backend recognizing `UNSPEC_REAL_MULT` forms during split/undo logic in `c6x.cc`. The build system invokes it from `config/c6x/t-c6x`.

## Integration Points
The generated `c6x-mult.md` is listed in `MD_INCLUDES` in `t-c6x`, so it feeds directly into GCC machine-description generation. `c6x.cc`’s delayed non-branch splitting logic explicitly creates `UNSPEC_REAL_MULT` patterns that must match what this script emits.

## Risks
The script is highly coupled to template placeholder spellings and assumes simple textual replacement is sufficient. There is no argument validation, no quoting around `$1`, and no `set -e`, so bad inputs can produce malformed output without much diagnostics. Because the output feeds machine-description generation, failures may appear far away from the script itself.

## Test/Build Signals
`config/c6x/t-c6x` contains the regeneration rule for `c6x-mult.md`, so normal `tic6x` backend builds exercise this script. Problems usually show up as generated `.md` diffs, recognizer generation failures, or mismatches in delayed-multiply codegen during C6X target compilation.
