# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/3.08/sys.mli
## Purpose
Operating-system interaction snapshot for argv, environment, filesystem, timing, and signal handling.

## Important APIs/Data Structures
notable functions: `argv`, `executable_name`, `file_exists`, `remove`, `rename`, `getenv`, `command`, `time`, `chdir`, `getcwd`, `readdir`, `interactive` named types: `signal_behavior` exceptions: `Break`

## Control Flow
Callers interrogate process and OS state (`argv`, `getenv`, `time`, `getcwd`) or issue side-effecting filesystem and process operations (`remove`, `rename`, `command`, `signal`). Because this is an `.mli` file, implementation details are intentionally absent; the control-flow discussion here is limited to the sequencing implied by the exported interface.

## Dependencies
This signature depends on runtime primitive `caml_sys_file_exists`, runtime primitive `caml_sys_remove`, runtime primitive `caml_sys_rename`, runtime primitive `caml_sys_getenv`, runtime primitive `caml_sys_system_command`, runtime primitive `caml_sys_time`, runtime primitive `caml_sys_chdir`, runtime primitive `caml_sys_getcwd`.

## Integration Points
This file sits under the versioned `interfaces/3.08` snapshot tree, so its direct role is to preserve the public surface of `sys` for that compiler release. Within the listed bundle, the large `dune-rules.inc` generator table shows that corresponding `stdcompat__...` module interfaces and implementations are emitted from templates, so this snapshot is an obvious upstream contract for compatibility generation, review, and drift detection. Any consumer that wants a uniform API across compiler versions has to reconcile this exact signature with neighboring version snapshots.

## Risks
Every function is environment-sensitive, and primitive-name changes plus newer helpers like `is_directory` alter the observable compatibility surface. The report is based strictly on the signature snapshot, so hidden implementation costs or invariants may exist behind abstract types.

## Test/Build Signals
Signature-only file: it does not implement behavior directly, so build confidence comes from type-checking downstream code against it rather than from local execution. Compared with `3.07`, `3.08` changes the surface: runtime primitive rebinding: `file_exists` `sys_file_exists` -> `caml_sys_file_exists`, `remove` `sys_remove` -> `caml_sys_remove`, `rename` `sys_rename` -> `caml_sys_rename`, `getenv` `sys_getenv` -> `caml_sys_getenv`, `command` `sys_system_command` -> `caml_sys_system_command`. Later `3.10` drift: added values: `is_directory`.
