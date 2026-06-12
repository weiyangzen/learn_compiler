# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.07/float.mli

## Purpose
This interface file declares floating-point constants, classification, arithmetic, and text conversion helpers. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type fpclass = fpclass = | FP_normal | FP_subnormal | FP_zero | FP_infinite | FP_nan`; `type t = float`; `type t = floatarray`
- Nested modules/module aliases: `module Array : sig`
- Representative exports: `external neg : float -> float = "%negfloat"`; `external add : float -> float -> float = "%addfloat"`; `external sub : float -> float -> float = "%subfloat"`; `external mul : float -> float -> float = "%mulfloat"`; `external div : float -> float -> float = "%divfloat"`; `external rem : float -> float -> float = "caml_fmod_float" "fmod"[@@unboxed ] [@@noalloc ]`; `external abs : float -> float = "%absfloat"`; `val infinity : float`

## Control Flow
- The module is mostly a flat collection of value-level helpers, so control flow lives in the caller: each function performs one transformation, comparison, conversion, or traversal and returns directly.
- Several operations are `external`, so their concrete execution path jumps straight into runtime primitives rather than OCaml code visible in this interface file.
- Nested modules split the surface into sub-protocols; callers typically enter through the parent module and then follow the nested module APIs for specialized state or data flows.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.07` under `stdcompat-current`
- immutable string values
- OCaml runtime primitives or C stubs referenced by `external` declarations

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.07`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Nested modules provide the main integration seams, letting consumer code bind to subordinate state types or functor arguments without importing unrelated top-level modules.
- Any implementation that satisfies this interface must preserve the runtime symbol contract named in the externals, which makes linker/runtime compatibility part of the integration boundary.

## Risks
- `external` bindings cross the OCaml/runtime boundary, so misuse can surface as runtime exceptions, platform-specific behavior, or invariants that the interface alone cannot enforce.
- Low-level or unsafe entry points bypass normal type or bounds guarantees and can corrupt program assumptions if used outside narrow runtime-aware code paths.
- Several operations are stateful or side-effecting, so ordering matters and tests should cover mutation, resource lifetimes, and interactions with shared global state.

## Test/Build Signals
- The file lives under `interfaces/4.07`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.07` API surface reproduced here.
- Because the interface declares runtime-backed externals, useful tests include compile/link coverage plus smoke tests that exercise the bound primitive on the target runtime.
- Functor/module-signature surfaces benefit from compilation tests that instantiate the module types, ensuring type equalities and variance annotations still match this interface.
