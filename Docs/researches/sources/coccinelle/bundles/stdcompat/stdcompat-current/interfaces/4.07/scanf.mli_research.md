# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.07/scanf.mli

## Purpose
This interface file declares typed formatted-input scanners layered over abstract scan buffers. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type in_channel`; `type scanbuf = in_channel`; `type file_name = string`; `type ('a, 'b, 'c, 'd) scanner = ('a, Scanning.in_channel, 'b, 'c, 'a -> 'd, 'd) format6 -> 'c`
- Exposed exceptions: `exception Scan_failure of string`
- Nested modules/module aliases: `module Scanning : sig`
- Representative exports: `module Scanning : sig`; `type in_channel`; `type scanbuf = in_channel`; `val stdin : in_channel`; `type file_name = string`; `val open_in : file_name -> in_channel`; `val open_in_bin : file_name -> in_channel`; `val close_in : in_channel -> unit`

## Control Flow
- Scanning starts from a `Scanning.in_channel` source, advances through the format descriptor, and threads parsed values into the typed scanner continuation until the final consumer is invoked.
- Nested modules split the surface into sub-protocols; callers typically enter through the parent module and then follow the nested module APIs for specialized state or data flows.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.07` under `stdcompat-current`
- typed format-string values
- legacy standard-library input channels
- OCaml input channels
- immutable string values

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.07`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Nested modules provide the main integration seams, letting consumer code bind to subordinate state types or functor arguments without importing unrelated top-level modules.
- Visible module references tie this interface to adjacent Stdlib/runtime modules: `Pervasives`.

## Risks
- Deprecated exports remain present for compatibility; callers that rely on them inherit migration debt and may differ from newer Stdlib usage patterns.
- The file exposes exceptions in its API surface; consumers need explicit handling paths for failure cases rather than assuming total functions.
- Several operations are stateful or side-effecting, so ordering matters and tests should cover mutation, resource lifetimes, and interactions with shared global state.
- Typed formatting/scanning APIs are powerful but sensitive to mismatched format expectations, which tend to fail at runtime or through confusing type errors during integration.

## Test/Build Signals
- The file lives under `interfaces/4.07`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.07` API surface reproduced here.
- As an `.mli`, it contributes API-shape checks more than standalone behavior; build failures will usually appear as signature mismatches in downstream implementation or consumer compilation.
- Deprecation attributes are observable test/build signals too: warning-based builds should confirm the intended compatibility shims still emit the expected notices.
- Functor/module-signature surfaces benefit from compilation tests that instantiate the module types, ensuring type equalities and variance annotations still match this interface.
