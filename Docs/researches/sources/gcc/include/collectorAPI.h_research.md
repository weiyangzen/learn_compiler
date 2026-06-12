# Research: sources/gcc/include/collectorAPI.h

## Purpose

This header exposes the user-callable API surface of `libcollector`. It provides a small control and annotation interface for starting, pausing, resuming, and enriching experiment data collection, especially around samples, threads, and dynamically loaded functions.

## Important APIs/data structures

- Experiment-wide control functions: `collector_sample`, `collector_pause`, `collector_resume`, `collector_terminate_expt`.
- Per-thread control functions: `collector_thread_pause`, `collector_thread_resume`.
- Dynamic-function registration: `collector_func_load`, `collector_func_unload`.
- Optional module registration, gated by `NEED_COLLECTOR_MODULE`: `collector_module_load`, `collector_module_unload`.
- Source-line mapping payload: `Lineno`, a struct containing `offset` and `lineno`.
- Thread identity dependency: `pthread_t` from `<pthread.h>`.

## Control flow

The header itself has no implementation flow, but its API implies a runtime protocol. A client can mark named samples, suspend or resume collection globally or per thread, and eventually terminate the experiment. When code is loaded dynamically, the client can announce the function name, alias, source name, virtual address, size, and optional line-number table via `collector_func_load`, then later remove that mapping with `collector_func_unload`.

The optional module APIs suggest a second integration level where entire loadable modules, not just individual functions, can be registered. Because those declarations only exist under `NEED_COLLECTOR_MODULE`, the build-time macro decides whether that part of the protocol is available to callers.

## Dependencies

- `<pthread.h>` for `pthread_t`.
- A linked implementation of `libcollector`; this header only supplies prototypes.
- C or C++ callers, with `extern "C"` preserving C linkage from C++.

## Integration points

- Can be embedded into instrumented applications or runtimes that want to cooperate explicitly with the collector.
- Thread-oriented APIs allow integration with schedulers or runtimes that know when specific threads should not be sampled.
- `collector_func_load` is the key bridge for JITs, plugin hosts, or other dynamic-code environments that need profiler-visible symbol and line metadata.
- The optional module hooks allow broader registration at shared-object or module granularity when enabled.

## Risks

- The API is stateful but the header does not define sequencing guarantees, error handling, or idempotency expectations.
- No return values are exposed, so failures must be silent or out-of-band from the caller’s perspective.
- Dynamic-code metadata uses raw pointers and sizes; stale addresses or mismatched `Lineno` tables could corrupt profiling attribution.
- Module APIs are conditional, so code using them must coordinate preprocessor configuration carefully.

## Test/build signals

- Build-time success mainly means the caller can see `pthread_t` and link against the collector library.
- Runtime validation would focus on whether samples, pauses, resumes, and dynamic-function annotations appear in collected experiment data.
- Thread-specific pause/resume behavior is an especially important integration signal because it depends on correct thread identity handling.
- Because the functions are declared `extern void`, link failures are a likely first signal when the implementation is missing.
