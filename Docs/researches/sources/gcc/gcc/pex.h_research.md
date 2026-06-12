# Research: sources/gcc/gcc/pex.h

## Purpose

`pex.h` defines lightweight RAII C++ wrappers around libiberty’s `pex` subprocess API and related `FILE *` handles. Its purpose is to make subprocess management in GCC safer and more idiomatic in C++ code by automatically freeing `pex_obj` state and, when appropriate, closing owned files.

## Important APIs and Data Structures

- `struct file_wrapper`
  - `ownership` enum distinguishes `owned` from `borrowed` file handles.
  - constructor stores the `FILE *` and ownership mode.
  - destructor closes the file only when ownership is `owned`.
  - `read_all()` reads the whole file into `std::vector<char>`; implementation lives in `pex.cc`.
  - fields: `FILE *m_file` and `ownership m_ownership`.
- `struct pex`
  - constructor calls `pex_init(flags, pname, tempbase)` and stores the returned `pex_obj *`.
  - destructor calls `pex_free(m_obj)`.
  - `run(...)` overloads:
    - direct `char * const *argv` forwarding,
    - `std::vector<std::string>` convenience overload implemented in `pex.cc`.
  - `input_file`, `input_pipe`, and `read_output` wrap libiberty file-returning helpers in `file_wrapper`.
  - field: `pex_obj *m_obj`.

## Control Flow

The header sets up a simple ownership model. A caller creates `pex`, which acquires a `pex_obj` immediately and frees it automatically on scope exit. Calls to `input_file`, `input_pipe`, or `read_output` produce `file_wrapper` objects that know whether they are responsible for closing the underlying `FILE *`. The comments note that handles returned by `pex_input_file`, `pex_input_pipe`, and `pex_read_output` are treated as borrowed because libiberty closes some of them internally on the first `pex_run`.

## Dependencies

- Depends on libiberty `pex_obj` and `pex_*` functions (`pex_init`, `pex_free`, `pex_run`, `pex_input_file`, `pex_input_pipe`, `pex_read_output`).
- Depends on C/C++ file and container types: `FILE`, `std::vector`, `std::string`, `std::unique_ptr`.
- Uses GCC assertion support through `gcc_assert`.

## Integration Points

- `pex.cc` supplies the implementation of the vector-based `run` overload and `file_wrapper::read_all`.
- GCC code that needs subprocess execution can use this wrapper instead of manual `pex_obj` lifecycle management.
- The ownership distinction is tailored to libiberty semantics, so this header is effectively an adapter layer between GCC C++ code and the C subprocess library.

## Risks

- `pex` does not check whether `pex_init` returned a null object; callers implicitly rely on libiberty to either succeed or handle failure through later API behavior.
- `file_wrapper` is a plain struct with default copy behavior visible in the header. Copying an `owned` wrapper would duplicate the raw pointer and could cause double-close unless call sites avoid copies or modern compilers elide them carefully. The file as shown does not declare deleted copy operations or move semantics.
- The “borrowed” comments encode a subtle lifetime contract with libiberty. Misunderstanding when `pex_run` closes a handle could lead to use-after-close or leaked descriptors.

## Test/Build Signals

- The most important correctness signal is RAII behavior under normal scope exit: `pex_free` and `fclose` should occur exactly once when ownership requires it.
- Useful tests would cover:
  - owned wrapper destruction closes files,
  - borrowed wrapper destruction does not close files prematurely,
  - vector-argument and raw-argv `run` overloads behave identically,
  - `read_output().read_all()` successfully captures subprocess output.
- Static review is also important here because the copyability/double-close risk is structural and may not fail deterministically in simple tests.
