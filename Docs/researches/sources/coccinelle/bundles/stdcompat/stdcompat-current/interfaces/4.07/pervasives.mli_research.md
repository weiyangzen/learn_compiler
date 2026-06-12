# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.07/pervasives.mli

## Purpose
This interface file declares the legacy standard prelude of operators, I/O, numeric conversions, and utility functions. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type fpclass = | FP_normal | FP_subnormal | FP_zero | FP_infinite | FP_nan`; `type in_channel`; `type out_channel`; `type open_flag = | Open_rdonly | Open_wronly | Open_append | Open_creat | Open_trunc | Open_excl | Open_binary | Open_text | Open_nonblock`; `type 'a ref = { mutable contents: 'a }`
- Exposed exceptions: `exception Exit`
- Nested modules/module aliases: `module LargeFile : sig`
- Representative exports: `external raise : exn -> 'a = "%raise"`; `external raise_notrace : exn -> 'a = "%raise_notrace"`; `val invalid_arg : string -> 'a`; `val failwith : string -> 'a`; `exception Exit`; `external (=) : 'a -> 'a -> bool = "%equal"`; `external (<>) : 'a -> 'a -> bool = "%notequal"`; `external (<) : 'a -> 'a -> bool = "%lessthan"`

## Control Flow
- There is little internal branching visible in the signature; the main sequencing comes from callers choosing which entry point to invoke and from runtime services behind external or aliased definitions.
- Several operations are `external`, so their concrete execution path jumps straight into runtime primitives rather than OCaml code visible in this interface file.
- Nested modules split the surface into sub-protocols; callers typically enter through the parent module and then follow the nested module APIs for specialized state or data flows.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.07` under `stdcompat-current`
- typed format-string values
- continuation-aware format descriptors
- OCaml output channels
- OCaml input channels
- mutable byte buffers
- immutable string values
- OCaml runtime primitives or C stubs referenced by `external` declarations

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.07`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Nested modules provide the main integration seams, letting consumer code bind to subordinate state types or functor arguments without importing unrelated top-level modules.
- Any implementation that satisfies this interface must preserve the runtime symbol contract named in the externals, which makes linker/runtime compatibility part of the integration boundary.

## Risks
- Deprecated exports remain present for compatibility; callers that rely on them inherit migration debt and may differ from newer Stdlib usage patterns.
- `external` bindings cross the OCaml/runtime boundary, so misuse can surface as runtime exceptions, platform-specific behavior, or invariants that the interface alone cannot enforce.
- The file exposes exceptions in its API surface; consumers need explicit handling paths for failure cases rather than assuming total functions.
- Low-level or unsafe entry points bypass normal type or bounds guarantees and can corrupt program assumptions if used outside narrow runtime-aware code paths.
- Several operations are stateful or side-effecting, so ordering matters and tests should cover mutation, resource lifetimes, and interactions with shared global state.

## Test/Build Signals
- The file lives under `interfaces/4.07`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.07` API surface reproduced here.
- Because the interface declares runtime-backed externals, useful tests include compile/link coverage plus smoke tests that exercise the bound primitive on the target runtime.
- Deprecation attributes are observable test/build signals too: warning-based builds should confirm the intended compatibility shims still emit the expected notices.
- Functor/module-signature surfaces benefit from compilation tests that instantiate the module types, ensuring type equalities and variance annotations still match this interface.
