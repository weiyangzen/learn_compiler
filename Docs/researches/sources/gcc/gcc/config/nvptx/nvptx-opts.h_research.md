# Research: sources/gcc/gcc/config/nvptx/nvptx-opts.h

## Purpose
This header defines the core NVPTX option enums used by option parsing and backend feature tests: the set of supported SM ISA targets and the supported PTX ISA versions.

## Important APIs/data structures
- `enum ptx_isa`: starts with `PTX_ISA_unset`, then expands one `PTX_ISA_SMxx` per `nvptx-sm.def` entry.
- `enum ptx_version`: enumerates supported PTX ISA versions from 3.1 through 7.8, with `PTX_VERSION_default` aliased to `PTX_VERSION_unset`.

## Control flow
Declarative only. The important mechanism is macro expansion of `nvptx-sm.def` into enum members.

## Dependencies
- Depends on `nvptx-sm.def` and the convention that `NVPTX_SM(XX, SEP)` expands cleanly in enum context.

## Integration points
- Used by generated headers, option parsing, and backend code that compares selected ISA/version values.
- Serves as the central enum definition that scripts and source code must agree with.

## Risks
- Enum ordering is semantically important because generated predicates compare `ptx_isa_option >= PTX_ISA_SMxx`.
- PTX version support is explicitly curated; forgetting to extend it when adding new ISA support will block newer toolchains.

## Test/build signals
- Build-time validation comes from successful option generation/compilation across code that consumes these enums.
- Regeneration consistency with `gen-opt.sh`, `gen-h.sh`, and `nvptx-sm.def` is critical.

