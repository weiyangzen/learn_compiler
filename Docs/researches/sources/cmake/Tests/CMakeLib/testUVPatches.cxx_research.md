# Research: sources/cmake/Tests/CMakeLib/testUVPatches.cxx

## Purpose
This file is a targeted regression test for patched libuv behavior around `uv_fs_mkdtemp`. It confirms that the asynchronous request exposes the created path back through the callback and that the directory actually exists.

## Important APIs/Data Structures
- `uv_fs_mkdtemp`, `uv_fs_t`, `uv_default_loop`, `uv_run`, `uv_fs_req_cleanup`, and `uv_loop_close`.
- `cmSystemTools::FileIsDirectory` and `RemoveADirectory`.
- Local template string `test-uv_fs_mkdtemp-XXXXXX`.

## Control Flow
- `test_uv_fs_mkdtemp` prepares a `uv_fs_t` whose `data` points at a `std::string`.
- It starts `uv_fs_mkdtemp` with a callback that copies `req->path` into that string.
- After running the default loop and cleaning up the request, it verifies the path names a real directory, removes it, and checks the template was replaced.
- `testUVPatches` runs the helper via `runTests`.

## Dependencies
- Bundled libuv headers.
- `cmSystemTools.h`.
- `testCommon.h`.

## Integration Points
- Serves as a regression guard for local libuv behavior that CMake depends on when creating temporary directories asynchronously.
- Uses the real default loop instead of wrapper abstractions.

## Risks
- The test closes the default loop directly, so assumptions about loop reuse matter if the executable ever grows more tests.
- Filesystem permissions or temp-directory creation limits can cause environmental failure unrelated to logic.

## Test/Build Signals
- Uses exact assertions on the libuv return code and directory existence.
- Prints an explanatory message if the created directory is missing.
- Returns the `runTests` aggregate status.
