# Research: sources/gcc/gcc/config/nvptx/gen-h.sh

## Purpose
This generator script emits `nvptx-gen.h`, a derived header defining `TARGET_SMxx` feature macros from the authoritative `nvptx-sm.def` list.

## Important APIs/data structures
- Determines `nvptx_dir`, `nvptx_sm_def`, and `gen_copyright_sh`.
- Extracts SM numbers with `grep` and `sed`.
- Emits a generated-file banner and sources `gen-copyright.sh c`.
- For each SM value, prints `#define TARGET_SM<sm> (ptx_isa_option >= PTX_ISA_SM<sm>)`.

## Control flow
The script computes the source definition file path, extracts the SM list, emits fixed prologue text, then loops over the list to print one macro definition per architecture level.

## Dependencies
- POSIX shell, `dirname`, `grep`, `sed`.
- Depends on `nvptx-sm.def` as the single source of supported SM values.
- Depends on `gen-copyright.sh`.

## Integration points
- Produces `nvptx-gen.h`, which is included by NVPTX C/C++ code such as the C front-end builtins file.
- Keeps generated feature macros synchronized with option enums derived from the same `.def` file.

## Risks
- If `nvptx-sm.def` formatting changes, the `grep`/`sed` extraction may silently break.
- Generated headers can become stale if the script is not rerun after architecture list changes.

## Test/build signals
- The generated file advertises itself as read-only and auto-generated.
- Useful checks are regenerating `nvptx-gen.h` and diffing it against the checked-in file.

