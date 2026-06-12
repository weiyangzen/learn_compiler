# Research: sources/gcc/contrib/gen_autofdo_event.py

## Purpose
This script discovers a suitable Linux `perf` branch-tracing event for AutoFDO profiling, primarily on Intel CPUs, and can also generate a reusable shell wrapper that selects the right event at runtime.

## Important APIs/data structures
Core functions are `get_cpustr()` and `find_event(eventurl, model)`. `target_events` lists candidate PMU event names. `eventmap` is a `defaultdict(list)` used only in `--script` mode to map perf event encodings to CPU models. CPU identity is encoded as strings like `GenuineIntel-6-55-<stepping>` or `GenuineIntel-6-<model>`.

## Control flow
The script parses `--all` and `--script`. Without `--all`, it inspects `/proc/cpuinfo` or `$CPUINFO` to identify the current CPU. It downloads Intel’s `mapfile.csv` from the `intel/perfmon` repository, filters `core` entries matching the current CPU or all CPUs, then downloads per-model JSON event descriptions and searches for any event in `target_events`. In normal mode it prints matches; in script mode it emits a shell script that probes CPU vendor, virtualization, and model, then runs `perf record -b -e <event>`.

## Dependencies
Depends on Python stdlib modules, internet access to GitHub raw content, Linux-style `/proc/cpuinfo`, and an eventual runtime environment with `perf`.

## Integration points
Generated output is intended for GCC AutoFDO collection workflows. The emitted shell wrapper explicitly references `contrib/gen_autofdo_event.py --all --script` as the regeneration path.

## Risks
Runtime depends on external network availability and a moving upstream perfmon dataset. Parsing `/proc/cpuinfo` is platform-specific. The emitted shell code contains vendor-specific fallback logic and may miss newer PMUs unless upstream data remains compatible.

## Test/build signals
There are no in-repo tests. Observable success is either a printed event mapping or a generated shell script ending in a `perf record` invocation; failure paths include `CPU ... not found` and `Branch event not found`.
