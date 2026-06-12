# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.06/sort.mli

## Purpose
This interface file declares deprecated sorting compatibility wrappers preserved for old callers. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Representative exports: `val list : ('a -> 'a -> bool) -> 'a list -> 'a list[@@ocaml.deprecated "Use List.sort instead."]`; `val array : ('a -> 'a -> bool) -> 'a array -> unit[@@ocaml.deprecated "Use Array.sort instead."]`; `val merge : ('a -> 'a -> bool) -> 'a list -> 'a list -> 'a list[@@ocaml.deprecated "Use List.merge instead."]`

## Control Flow
- This is a declaration-only interface, so observable control flow is primarily the call graph that downstream code constructs from the exported signatures.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.06` under `stdcompat-current`

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.06`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.

## Risks
- Deprecated exports remain present for compatibility; callers that rely on them inherit migration debt and may differ from newer Stdlib usage patterns.

## Test/Build Signals
- The file lives under `interfaces/4.06`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.06` API surface reproduced here.
- As an `.mli`, it contributes API-shape checks more than standalone behavior; build failures will usually appear as signature mismatches in downstream implementation or consumer compilation.
- Deprecation attributes are observable test/build signals too: warning-based builds should confirm the intended compatibility shims still emit the expected notices.
