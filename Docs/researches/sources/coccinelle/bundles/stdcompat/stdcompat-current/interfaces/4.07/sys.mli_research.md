# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.07/sys.mli

## Purpose
This interface file declares runtime and operating-system queries, filesystem operations, and process/environment hooks. Within `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces`, it acts as a version-pinned description of what downstream code may rely on when targeting the mirrored OCaml standard-library surface.

## Important APIs/Data Structures
- Key types: `type backend_type = | Native | Bytecode | Other of string`; `type signal_behavior = | Signal_default | Signal_ignore | Signal_handle of (int -> unit)`
- Exposed exceptions: `exception Break`
- Representative exports: `val argv : string array`; `val executable_name : string`; `external file_exists : string -> bool = "caml_sys_file_exists"`; `external is_directory : string -> bool = "caml_sys_is_directory"`; `external remove : string -> unit = "caml_sys_remove"`; `external rename : string -> string -> unit = "caml_sys_rename"`; `external getenv : string -> string = "caml_sys_getenv"`; `val getenv_opt : string -> string option`

## Control Flow
- The exported functions mostly broker runtime services: calls enter process-global or explicit runtime state, trigger side effects, and return observations or updated handles representing the new runtime state.
- Several operations are `external`, so their concrete execution path jumps straight into runtime primitives rather than OCaml code visible in this interface file.

## Dependencies
- the versioned stdcompat interface bundle for OCaml `4.07` under `stdcompat-current`
- immutable string values
- OCaml runtime primitives or C stubs referenced by `external` declarations

## Integration Points
- The interface is one node in the versioned `stdcompat` mirror for OCaml `4.07`; downstream compatibility wrappers can re-export or compare against it to support multiple compiler releases.
- Any implementation that satisfies this interface must preserve the runtime symbol contract named in the externals, which makes linker/runtime compatibility part of the integration boundary.

## Risks
- `external` bindings cross the OCaml/runtime boundary, so misuse can surface as runtime exceptions, platform-specific behavior, or invariants that the interface alone cannot enforce.
- The file exposes exceptions in its API surface; consumers need explicit handling paths for failure cases rather than assuming total functions.
- Several operations are stateful or side-effecting, so ordering matters and tests should cover mutation, resource lifetimes, and interactions with shared global state.

## Test/Build Signals
- The file lives under `interfaces/4.07`, so the primary build signal is whether `stdcompat` can type-check consumers against the OCaml `4.07` API surface reproduced here.
- Because the interface declares runtime-backed externals, useful tests include compile/link coverage plus smoke tests that exercise the bound primitive on the target runtime.
