# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/sys.mli

## Purpose
Defines process, runtime, environment, filesystem, signal, and operating-system query functions. This `sys` interface is the OCaml `4.14` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `backend_type`, `signal_behavior`, `extra_prefix`, `extra_info`, `ocaml_release_info`, `immediate64`, `repr`.
- Module and functor surface: `Non_immediate`, `Immediate`, `Immediate64`, `Make`.
- Representative values/functions: `executable_name`, `getenv_opt`, `interactive`, `os_type`, `backend_type`, `unix`, `win32`, `cygwin`, `word_size`, `int_size`, `big_endian`, `max_string_length`.
- Low-level externals: `argv`, `file_exists`, `is_directory`, `remove`, `rename`, `getenv`, `command`, `time`.
- Exceptions and error signals: `Break`.

## Control Flow
The API suggests request/observe control flow: query runtime or OS state, conditionally branch on the result, and then invoke file/process/signal actions that affect the surrounding execution environment.

## Dependencies
- Explicit module references in the signature: `Immediate`, `Non_immediate`.
- Runtime/compiler primitive bindings: `%sys_argv`, `caml_sys_file_exists`, `caml_sys_is_directory`, `caml_sys_remove`, `caml_sys_rename`, `caml_sys_getenv`, `caml_sys_system_command`, `caml_sys_time`, `caml_sys_time_unboxed`, `caml_sys_chdir`, `caml_sys_mkdir`, `caml_sys_rmdir`.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `4.14`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It bridges library code to OS-visible state such as paths, environment variables, signals, files, and process metadata. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- Most functions are environment-dependent, making portability, signal handling, and filesystem/process assumptions the key risks.
- The exposed surface includes stateful or low-level behavior that is hard to validate by type checking alone; runtime tests need to cover exceptional paths and resource/liveness concerns.

## Test/Build Signals
- Signature inventory from this file: `7` type declarations, `2` module types, `2` modules/functors, `50` `val` items, `17` `external` bindings, `1` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `4.14` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
