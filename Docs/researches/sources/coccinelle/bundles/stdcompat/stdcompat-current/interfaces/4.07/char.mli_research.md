# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.07/char.mli

## Purpose
This interface file declares character conversion, case-mapping, and comparison helpers. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type t = char`
- Representative exports: `external code : char -> int = "%identity"`; `val chr : int -> char`; `val escaped : char -> string`; `val lowercase : char -> char[@@ocaml.deprecated "Use Char.lowercase_ascii instead."]`; `val uppercase : char -> char[@@ocaml.deprecated "Use Char.uppercase_ascii instead."]`; `val lowercase_ascii : char -> char`; `val uppercase_ascii : char -> char`; `type t = char`

## Control Flow
- The module is mostly a flat collection of value-level helpers, so control flow lives in the caller: each function performs one transformation, comparison, conversion, or traversal and returns directly.
- Several operations are `external`, so their concrete execution path jumps straight into runtime primitives rather than OCaml code visible in this interface file.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.07` under `stdcompat-current`
- immutable string values
- OCaml runtime primitives or C stubs referenced by `external` declarations

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.07`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Any implementation that satisfies this interface must preserve the runtime symbol contract named in the externals, which makes linker/runtime compatibility part of the integration boundary.

## Risks
- Deprecated exports remain present for compatibility; callers that rely on them inherit migration debt and may differ from newer Stdlib usage patterns.
- `external` bindings cross the OCaml/runtime boundary, so misuse can surface as runtime exceptions, platform-specific behavior, or invariants that the interface alone cannot enforce.
- Low-level or unsafe entry points bypass normal type or bounds guarantees and can corrupt program assumptions if used outside narrow runtime-aware code paths.

## Test/Build Signals
- The file lives under `interfaces/4.07`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.07` API surface reproduced here.
- Because the interface declares runtime-backed externals, useful tests include compile/link coverage plus smoke tests that exercise the bound primitive on the target runtime.
- Deprecation attributes are observable test/build signals too: warning-based builds should confirm the intended compatibility shims still emit the expected notices.
