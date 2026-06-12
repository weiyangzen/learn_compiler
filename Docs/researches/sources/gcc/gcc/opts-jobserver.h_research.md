# Research: sources/gcc/gcc/opts-jobserver.h

## Purpose
`opts-jobserver.h` declares the small state object GCC uses to interact with GNU make’s jobserver. It abstracts discovery, connection, token acquisition, and token return for both classic file-descriptor jobservers and GNU make 4.4 FIFO jobservers.

## Important APIs/data structures
- `struct jobserver_info` owns the jobserver state.
- Methods are `jobserver_info()`, `connect()`, `disconnect()`, `get_token()`, and `return_token()`.
- Key fields are `error_msg`, `skipped_makeflags`, `rfd`, `wfd`, `pipe_path`, `pipefd`, `is_active`, and `is_connected`.

## Control flow
- The header only declares the flow, but the intended lifecycle is clear: construct to probe `MAKEFLAGS`, `connect` if active, `get_token` before parallel work, `return_token` afterward, then `disconnect`.

## Dependencies
- Uses `std::string` directly via `using namespace std;`.
- The actual method implementations are not in this header; within the listed subset they live at the end of `sources/gcc/gcc/opts-common.cc`.

## Integration points
- Although declared under `opts-*`, this type is a general utility for GCC components that need make-coordinated parallelism.
- Inclusion from `sources/gcc/gcc/opts-common.cc` shows the option layer currently provides the implementation unit for the type.

## Risks
- `using namespace std;` in a header is unusually broad and can leak names into includers.
- The interface exposes mutable state publicly, so callers can violate invariants around file descriptors and connection flags.
- Because implementation is split into another source file, build organization rather than file naming determines where behavior actually lives.

## Test/build signals
- No tests are declared here.
- Build signal is successful compilation/linkage against the implementation in `sources/gcc/gcc/opts-common.cc`; runtime confidence would come from jobserver-aware parallel execution tests.
