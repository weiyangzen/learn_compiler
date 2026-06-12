# Research: sources/gcc/gcc/config/bpf/core-builtins.cc

## Purpose
This file implements BPF CO-RE builtin handling end to end. It captures enum metadata during parsing, validates and canonicalizes CO-RE builtin calls, deduplicates relocation requests, rewrites attributed and builtin-based field accesses in GIMPLE, lowers them into the internal `__builtin_core_reloc`, expands that builtin into `UNSPEC_CORE_RELOC` RTL, and emits final `.BTF.ext` relocation records.

## Important APIs/Data Structures
- `struct cr_builtins` is the core per-relocation payload: source type/expression, default value, relocation kind, originating builtin, original argument expression, and access-node anchor.
- `builtins_data` is a GC-managed vector of deduplicated relocation descriptors indexed by the internal builtin.
- `struct builtin_helpers` maps each public CO-RE builtin to its kind-decoder, dedup comparator, packer, processor, and purity flag.
- `enum cr_decision`, `struct cr_local`, and `struct cr_final` separate validation-time decisions from emission-time relocation data.
- `bpf_enum_mappings` caches parse-time enum constants so `__builtin_preserve_enum_value` can recover symbols after folding.
- Exported entry points include:
  - `bpf_init_core_builtins`
  - `bpf_resolve_overloaded_core_builtin`
  - `bpf_expand_core_builtin`
  - `bpf_output_core_reloc`
  - `make_pass_lower_bpf_core`
  - `bpf_handle_plugin_finish_type`

## Control Flow
- Initialization:
  - `bpf_init_core_builtins` fills `core_builtin_helpers` and registers a parser plugin callback on `PLUGIN_FINISH_TYPE` to snapshot enum values before folding destroys them.
- Early frontend lowering:
  - `bpf_resolve_overloaded_core_builtin` is called from `bpf.cc` during overloaded builtin resolution.
  - `__builtin_preserve_access_index` is handled specially by walking and rewriting field expressions directly.
  - Other public CO-RE builtins are validated and converted into calls to the internal `__builtin_core_reloc`, indexed into `builtins_data`.
- Validation/packing:
  - `pack_field_expr`, `pack_type`, and `pack_enum_value` verify the input shape, compute compile-time default values, and select relocation kinds.
  - Helpers like `compute_field_expr`, `core_field_info`, and `bpf_core_get_index` analyze nested struct/union/array expressions and build the accessor-string model used by libbpf.
- GIMPLE pass:
  - `execute_lower_bpf_core` first splits mixed CO-RE/non-CO-RE expressions (`gimple_core_early_split_expr`) and then synthesizes explicit CO-RE access rewrites (`core_make_builtins`) for attributed aggregate accesses.
  - The pass is registered as `bpf_core_lower`.
- RTL/final emission:
  - `bpf_expand_core_builtin` converts the internal builtin into `UNSPEC_CORE_RELOC`, preserving the default value and relocation index.
  - `bpf_output_core_reloc` finds those unspecs during assembly output, labels the target instruction, post-processes type/value relocations if necessary, and calls `make_core_relo`, which in turn pushes records into `.BTF.ext`.

## Dependencies
- Depends on GCC tree/gimple/plugin infrastructure, including tree walking, gimplification, pass management, and plugin callbacks.
- Uses BTF/CTF helpers from `btf.h`, `ctfc.h`, and `btfext-out.h`.
- Called from `bpf.cc` for builtin registration, overload resolution, builtin expansion, and final asm-side relocation emission.

## Integration Points
- This file is the semantic bridge between user-facing CO-RE builtins/attributes and backend-specific relocation machinery.
- It integrates parse-time plugins, middle-end tree rewriting, RTL expansion, and final debug-info emission.
- The pass registered in `bpf-passes.def` depends on this file to preserve CO-RE-relevant structure before other lowering passes erase it.

## Risks
- The implementation spans multiple compiler phases; bugs often manifest far from their source phase.
- Expression-shape validation is complex and intentionally clang-compatible in places, so edge-case divergence can break loader compatibility.
- The parser plugin mutates plugin-registration state dynamically; cleanup paths (`remove_parser_plugin`) matter to avoid leaked callbacks or incorrect global state.
- Deduplication of builtin data assumes structural identity heuristics; incorrect comparators can merge distinct relocations or miss duplicates.

## Test/Build Signals
- CO-RE regression tests should cover:
  - field, type, and enum builtins
  - `preserve_access_index` as both builtin and attribute
  - nested struct/union/array accessors
  - packed-struct warnings
  - deduplicated and repeated relocations
  - emitted accessor strings and relocation kinds in `.BTF.ext`
- Pass-dump tests should confirm `bpf_core_lower` rewrites expected GIMPLE patterns.
- Negative tests should verify diagnostics for invalid argument shapes, unsupported variable offsets/sizes, disabled CO-RE mode, and oversized enum representations.
