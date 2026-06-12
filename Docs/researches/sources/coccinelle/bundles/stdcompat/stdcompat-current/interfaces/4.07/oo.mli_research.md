# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.07/oo.mli

## Purpose
This interface file declares low-level object-system helpers for copying objects and accessing method tags. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Representative exports: `val copy : (< .. >  as 'a) -> 'a`; `external id : < .. >  -> int = "%field1"`; `val new_method : string -> CamlinternalOO.tag`; `val public_method_label : string -> CamlinternalOO.tag`

## Control Flow
- There is little internal branching visible in the signature; the main sequencing comes from callers choosing which entry point to invoke and from runtime services behind external or aliased definitions.
- Several operations are `external`, so their concrete execution path jumps straight into runtime primitives rather than OCaml code visible in this interface file.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.07` under `stdcompat-current`
- immutable string values
- runtime method tags
- OCaml runtime primitives or C stubs referenced by `external` declarations

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.07`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Visible module references tie this interface to adjacent Stdlib/runtime modules: `CamlinternalOO`.
- Any implementation that satisfies this interface must preserve the runtime symbol contract named in the externals, which makes linker/runtime compatibility part of the integration boundary.

## Risks
- `external` bindings cross the OCaml/runtime boundary, so misuse can surface as runtime exceptions, platform-specific behavior, or invariants that the interface alone cannot enforce.

## Test/Build Signals
- The file lives under `interfaces/4.07`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.07` API surface reproduced here.
- Because the interface declares runtime-backed externals, useful tests include compile/link coverage plus smoke tests that exercise the bound primitive on the target runtime.
