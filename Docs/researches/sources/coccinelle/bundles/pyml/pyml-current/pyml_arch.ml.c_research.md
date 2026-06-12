# Research: sources/coccinelle/bundles/pyml/pyml-current/pyml_arch.ml.c

## Purpose

`pyml_arch.ml.c` is a tiny preprocessed OCaml source fragment that captures platform differences needed by pyml. It classifies the host OS into `Windows`, `Mac`, or `Unix`, and it provides the `fd_of_int` binding used to turn integer file descriptors or handles into `Unix.file_descr` values in a platform-correct way.

## Important APIs and Data Structures

- Preprocessor macros `PLATFORM_NAME` and optional `WIN_HANDLE_FD` determine the generated OCaml code shape.
- `type t = Windows | Mac | Unix` is the platform enum exposed to OCaml code.
- `let os = PLATFORM_NAME` materializes the compile-time platform choice as an OCaml value.
- `external fd_of_int` is either bound to the custom C primitive `win_handle_fd` on Windows or implemented as `%identity` elsewhere.

## Control Flow

1. C preprocessor conditionals detect the target platform using `__APPLE__`, `WIN32` / `_WIN32`, or `unix`.
2. Based on that detection, the file emits OCaml code defining the concrete `os` value.
3. A second conditional selects the implementation strategy for `fd_of_int`: Windows uses a custom primitive to reinterpret handles safely, while non-Windows platforms use the integer identity coercion.

## Dependencies

- Depends on the build pipeline preprocessing `.ml.c` into OCaml source before compilation.
- On Windows it depends on an external primitive named `win_handle_fd` being provided elsewhere in the build.
- On non-Windows platforms it depends only on the OCaml `Unix.file_descr` representation being compatible with `%identity`.

## Integration Points

- `py.ml` consults `Pyml_arch.os` when deciding whether to use `otool -L` or `ldd` for Python shared-library inspection.
- Any code that needs to translate integer descriptors into `Unix.file_descr` for wrapper calls can use `Pyml_arch.fd_of_int` instead of baking in platform assumptions.

## Risks

- The platform split is intentionally coarse; anything outside the recognized macro set is a hard build error.
- `%identity` for non-Windows relies on OCaml runtime representation assumptions for `Unix.file_descr`, which is conventional but still representation-sensitive.
- Because this file is preprocessed, build misconfiguration that skips preprocessing would produce invalid OCaml source.

## Test and Build Signals

- Build success itself is the first signal: the file must be preprocessed with the expected platform macros defined.
- An unsupported platform triggers an explicit compile-time error: `"Unknown platform"`.
- Runtime/library-discovery behavior in `py.ml` indirectly exercises the correctness of `os`, especially on macOS versus other Unix targets.
