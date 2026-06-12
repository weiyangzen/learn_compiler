# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.07/digest.mli

## Purpose
This interface file declares MD5 digest construction, serialization, and hex conversion helpers. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type t = string`
- Representative exports: `type t = string`; `val compare : t -> t -> int`; `val equal : t -> t -> bool`; `val string : string -> t`; `val bytes : bytes -> t`; `val substring : string -> int -> int -> t`; `val subbytes : bytes -> int -> int -> t`; `external channel : in_channel -> int -> t = "caml_md5_chan"`

## Control Flow
- There is little internal branching visible in the signature; the main sequencing comes from callers choosing which entry point to invoke and from runtime services behind external or aliased definitions.
- Several operations are `external`, so their concrete execution path jumps straight into runtime primitives rather than OCaml code visible in this interface file.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.07` under `stdcompat-current`
- OCaml output channels
- OCaml input channels
- mutable byte buffers
- immutable string values
- OCaml runtime primitives or C stubs referenced by `external` declarations

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.07`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Any implementation that satisfies this interface must preserve the runtime symbol contract named in the externals, which makes linker/runtime compatibility part of the integration boundary.

## Risks
- `external` bindings cross the OCaml/runtime boundary, so misuse can surface as runtime exceptions, platform-specific behavior, or invariants that the interface alone cannot enforce.

## Test/Build Signals
- The file lives under `interfaces/4.07`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.07` API surface reproduced here.
- Because the interface declares runtime-backed externals, useful tests include compile/link coverage plus smoke tests that exercise the bound primitive on the target runtime.
