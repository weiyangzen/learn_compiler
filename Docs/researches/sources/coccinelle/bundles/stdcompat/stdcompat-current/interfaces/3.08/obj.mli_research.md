# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.08/obj.mli
## Purpose
Low-level runtime object inspection and mutation interface that exposes raw representation primitives.

## Important APIs/Data Structures
notable functions: `repr`, `obj`, `magic`, `is_block`, `is_int`, `tag`, `set_tag`, `size`, `truncate`, `field`, `set_field`, `new_block` named types: `t`

## Control Flow
Callers convert values to `Obj.t`, inspect tags/fields/size, and may mutate or duplicate raw blocks. This is representation-level control flow rather than typed data flow. Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on runtime primitive `%identity`, runtime primitive `caml_obj_is_block`, runtime primitive `%obj_is_int`, runtime primitive `caml_obj_tag`, runtime primitive `caml_obj_set_tag`, runtime primitive `%obj_size`.

## Integration Points
This file sits under the versioned `interfaces/3.08` snapshot tree, so its direct role is to preserve the public surface of `obj` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
This is one of the sharpest APIs in the bundle: type safety is intentionally bypassed, runtime tag constants evolve, and misuse can corrupt invariants silently. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Compared with `3.07`, `3.08` changes the surface: added values: `int_tag`, `out_of_heap_tag`; runtime primitive rebinding: `is_block` `obj_is_block` -> `caml_obj_is_block`, `tag` `obj_tag` -> `caml_obj_tag`, `set_tag` `obj_set_tag` -> `caml_obj_set_tag`, `truncate` `obj_truncate` -> `caml_obj_truncate`, `new_block` `obj_block` -> `caml_obj_block`. No later drift is visible inside the listed version slice for this module.
