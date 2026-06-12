# Research: sources/gcc/gcc/config/nvptx/gen-opt.sh

## Purpose
This generator emits the option-enum fragment for NVPTX `-misa=` handling, producing enum metadata entries derived from the supported SM list.

## Important APIs/data structures
- Reads SM values from `nvptx-sm.def`.
- Sources `gen-copyright.sh opt`.
- Emits an `Enum` block for `ptx_isa`.
- Emits one `EnumValue` block per SM as `String(sm_<sm>) Value(PTX_ISA_SM<sm>)`.
- Tracks the last SM to avoid a trailing blank line.

## Control flow
The script extracts the SM list, remembers the final value, prints a fixed prologue and enum declaration, then loops over SM values to emit option-table fragments with controlled separators.

## Dependencies
- POSIX shell, `grep`, `sed`.
- Depends on `nvptx-sm.def` and `gen-copyright.sh`.
- The comment references `nvptx.opt` and GCC’s `gtyp` processing as downstream constraints.

## Integration points
- Produces generated option metadata consumed by GCC option processing for the NVPTX backend.
- Must stay consistent with `nvptx-opts.h` and `nvptx-gen.h`, which derive from the same SM list.

## Risks
- The commented-out `HeaderInclude` block documents a real duplication hazard with `gtyp-input.list`; removing that guard would break builds.
- Any mismatch between generated enum values and backend expectations would break `-misa=` parsing.

## Test/build signals
- Regeneration/diff of the produced option fragment is the primary build signal.
- The inline comment about `s-gtype` failure is an important maintenance signal tied to the GCC build system.

