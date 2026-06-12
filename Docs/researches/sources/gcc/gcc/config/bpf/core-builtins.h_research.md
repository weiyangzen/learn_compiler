# Research: sources/gcc/gcc/config/bpf/core-builtins.h

## Purpose
This header declares the public builtin codes and helper enums for BPF-specific builtins, especially the CO-RE family. It also exports the initialization, overload-resolution, expansion, and asm-output hooks implemented in `core-builtins.cc`.

## Important APIs/Data Structures
- `enum bpf_builtins` assigns machine-dependent builtin IDs for packet-load helpers, public CO-RE builtins, and the internal `BPF_BUILTIN_CORE_RELOC`.
- Helper enums define the user-visible kind spaces:
  - `bpf_field_info_kind`
  - `bpf_type_id_kind`
  - `bpf_type_info_kind`
  - `bpf_enum_value_kind`
- `extern GTY (()) tree bpf_builtins[(int) BPF_BUILTIN_MAX];` exposes the builtin decl table.
- Exported routines:
  - `bpf_init_core_builtins`
  - `bpf_expand_core_builtin`
  - `bpf_resolve_overloaded_core_builtin`
  - `bpf_output_core_reloc`

## Control Flow
- This file has no runtime logic; it defines the identifiers and APIs that `bpf.cc` uses to register builtins and delegate CO-RE handling.

## Dependencies
- Includes `btfext-out.h` for relocation-kind definitions shared with the CO-RE pipeline.
- Depends on GCC tree/RTL types at include sites.
- Coupled to the builtin registration and lowering logic in `core-builtins.cc`.

## Integration Points
- Shared between frontend builtin registration in `bpf.cc` and semantic processing in `core-builtins.cc`.
- The enum values form part of the contract with `DECL_MD_FUNCTION_CODE`.

## Risks
- The internal `BPF_BUILTIN_CORE_RELOC` marker must stay synchronized with both the builtin table and resolver/expander dispatch logic.
- Reordering builtin IDs changes machine-dependent builtin codes and can break the dispatch assumptions in `bpf.cc`.

## Test/Build Signals
- Backend compilation and builtin-expansion tests are the main validation signals.
- CO-RE tests should indirectly verify that the public kind enums still map to the intended relocation kinds.
