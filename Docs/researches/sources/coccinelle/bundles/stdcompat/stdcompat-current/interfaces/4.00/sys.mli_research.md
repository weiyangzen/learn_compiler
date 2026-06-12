# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.00/sys.mli

## Purpose
This file captures the OCaml 4.00 public interface for `sys` inside `stdcompat`. Its role is to pin standard-library compatibility signatures so compatibility layers can compile against a stable signature set for this compiler release.

## Important APIs/Data Structures
The exported callable surface is declarative and centered on `argv`, `executable_name`, `file_exists`, `is_directory`, `remove`, `rename`, `getenv`, `command`, `time`, `chdir`, .... The `.mli` does not encode implementation bodies, but the signatures define the operations downstream compatibility code can assume exist for this OCaml version.

Representative exported entries:
- `val argv : string array`
- `val executable_name : string`
- `external file_exists : string -> bool = "caml_sys_file_exists"`
- `external is_directory : string -> bool = "caml_sys_is_directory"`
- `external remove : string -> unit = "caml_sys_remove"`
- `external rename : string -> string -> unit = "caml_sys_rename"`
- `external getenv : string -> string = "caml_sys_getenv"`
- `external command : string -> int = "caml_sys_system_command"`
- `external time : unit -> float = "caml_sys_time"`
- `external chdir : string -> unit = "caml_sys_chdir"`
- `external getcwd : unit -> string = "caml_sys_getcwd"`
- `external readdir : string -> string array = "caml_sys_read_directory"`
- `val interactive : bool ref`
- `val os_type : string`
- `val word_size : int`
- `val big_endian : bool`
- `val max_string_length : int`
- `val max_array_length : int`
- `external signal : int -> signal_behavior -> signal_behavior = "caml_install_signal_handler"`
- `val set_signal : int -> signal_behavior -> unit`
- `...`

Key type definitions include `type signal_behavior`; exception contracts such as `Break`.

Representative type/module entries:
- `type signal_behavior = | Signal_default | Signal_ignore | Signal_handle of (int -> unit)`
- `exception Break`

## Control Flow
Most functions are direct runtime hooks rather than algorithmic pipelines in this file. Callers invoke primitives, the OCaml runtime performs the underlying effect, and control either returns normally or raises documented exceptions for invalid state.

## Dependencies
No explicit capitalized module references appear in the interface text; dependencies are mostly built-in types and runtime conventions.

## Integration Points
The file integrates primarily through OCaml standard-library naming and signature compatibility rather than project-local calls. `external` declarations indicate ABI-level integration with OCaml runtime primitives or C stubs.

## Risks
Key risks include the surface depends on runtime primitives, so behavior can differ across compiler versions or runtime configurations; multiple APIs signal failure by exception, so wrappers must preserve raising behavior and edge-case messages.

## Test/Build Signals
The path under `interfaces/4.00` is itself a build signal: this file is meant to mirror the OCaml 4.00 signature surface for `stdcompat`. Successful builds require the expected runtime primitive names and calling conventions to remain available. No executable tests or implementation code live in this `.mli`, so the strongest direct signal here is whether downstream modules type-check against the declared interface.
