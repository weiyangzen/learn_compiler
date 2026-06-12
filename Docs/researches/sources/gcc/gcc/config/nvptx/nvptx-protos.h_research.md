# Research: sources/gcc/gcc/config/nvptx/nvptx-protos.h

## Purpose
This header is the exported function and enum declaration surface for the NVPTX backend. It exposes front-end hooks, asm output helpers, expansion helpers, and target predicates implemented primarily in `nvptx.cc`.

## Important APIs/data structures
- `enum nvptx_shuffle_kind`: `SHUFFLE_UP`, `SHUFFLE_DOWN`, `SHUFFLE_BFLY`, `SHUFFLE_IDX`, `SHUFFLE_MAX`.
- Always-visible declarations for asm emission, builtins, pragmas, alignment, and PTX version conversion.
- `#ifdef RTX_CODE` declarations for RTL expansion and instruction-output helpers such as `nvptx_expand_call`, `nvptx_gen_shuffle`, `nvptx_output_mov_insn`, `nvptx_output_atomic_insn`, and memory-space predicates.

## Control flow
No runtime logic here. The main structure is conditional API exposure: tree/front-end level declarations are always visible, while RTL-facing declarations appear only when `RTX_CODE` is defined.

## Dependencies
- Depends on GCC core types such as `tree`, `rtx`, `rtx_insn`, `machine_mode`, and `HOST_WIDE_INT` being available from includers.

## Integration points
- Shared by multiple NVPTX source files, including front-end glue and backend implementation files.
- Encodes the public backend API surface that other target components compile against.

## Risks
- Prototype drift from `nvptx.cc` would surface as compile failures or, worse, C++ signature mismatches.
- The `RTX_CODE` split means includers must see the right GCC internal headers before including this file.

## Test/build signals
- Successful backend compilation is the primary signal.
- Good coverage requires both front-end build paths and RTL-enabled backend builds that exercise the conditional declarations.

