# Research: sources/gcc/gcc/jit/jit-tempdir.cc

## Purpose
This file implements secure temporary-directory management for libgccjit. It creates a per-compilation working directory, exposes canonical paths for fake source/assembly/shared-object outputs, tracks additional temporary files, and removes everything unless the keep-intermediates option is enabled.

## Important APIs/data structures
- `make_tempdir_path_template()` on non-Windows: builds a `mkdtemp` template under `choose_tmpdir()`.
- `gcc::jit::tempdir::tempdir(...)`: initializes state.
- `bool tempdir::create()`: creates the directory and assigns `fake.c`, `fake.s`, and `fake.so` paths.
- `tempdir::~tempdir()`: prints the location when preserving intermediates, otherwise unlinks files and removes the directory.
- Member storage from the header: path pointers and `m_tempfiles`.

## Control flow
On Unix-like systems, creation calls `choose_tmpdir`, appends `libgccjit-XXXXXX`, and passes it to `mkdtemp`; on Windows it delegates to `win_mkdtemp`. If directory creation succeeds, the object synthesizes fixed filenames inside it. Destruction either preserves the directory or iterates through known artifacts (`fake.s`, `fake.so`, extra tempfiles) unlinking each before calling `rmdir`, then frees owned path buffers.

## Dependencies
- GCC/libiberty environment via `config.h`, `system.h`, `coretypes.h`, and utilities like `choose_tmpdir`, `concat`, `XNEWVEC`, `FOR_EACH_VEC_ELT`.
- Logging through `jit-tempdir.h` / `log_user`.
- Windows path creation helper from `jit-w32.h`.

## Integration points
- Playback compilation uses the generated paths as working filenames, even when `fake.c` never physically exists.
- `jit-result` may inherit the `tempdir` to delay cleanup until the compiled DSO is unloaded.
- Dump files and ahead-of-time artifacts can register themselves through `add_temp_file`.

## Risks
- Cleanup assumes the directory is empty after tracked deletions; untracked files will cause `rmdir` failure silently here.
- `fake.c` is never removed because it may never exist; other future artifacts must be explicitly registered or they leak.
- Raw path allocation and aliasing (`m_path_tempdir` may alias `m_path_template`) requires careful maintenance.
- Windows and non-Windows paths diverge significantly, so behavior parity depends on `jit-w32.cc`.

## Test/build signals
- Comments emphasize secure permissions and explicit cleanup semantics, indicating security-sensitive design.
- The code is full of platform-conditional paths and logging, which are typical integration-test targets.
- The mention of ahead-of-time artifacts and dumpfiles shows this module is exercised by more than just in-memory JIT use.
