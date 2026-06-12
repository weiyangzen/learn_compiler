# Research: sources/cmake/Tests/RunCMake/find_package/RunCMakeTest.cmake

## Purpose
Top-level RunCMake driver for the `find_package` regression suite. It enumerates scenario scripts, attaches extra command-line options for selected cases, and gates platform-specific tests such as Windows registry and MSYS behavior.

## Important APIs/Data Structures
Important APIs and data carriers are commands `include`, `run_cmake`, `run_cmake_with_options`, `if`, `endif`, `else`, `file`, `foreach`; variables `REGISTRY_VIEW`, `LIST_DIRECTORIES`, `IS_DIRECTORY`, `WINDOWS_REGISTRY`, `TO_NATIVE_PATH_LIST`.

## Control Flow
The script runs in straightforward CMake order and iterates over a variable list to replay the same lookup under multiple root/path settings; delegates with `include()` to `RunCMake`; spawns subprocesses to create symlinks, import registry keys, or query host tools.

## Dependencies
Key dependencies are built-in CMake commands such as `include`, `run_cmake`, `run_cmake_with_options`, `if`, `endif`, `else`; nearby fixture files `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`, `ConfigureLogParameters2-stderr.txt`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
Its signal comes from transitive execution inside the local RunCMake `find_package` test subset. The scenario emits debug-find traces, so noise or reordered probes are test-significant.
