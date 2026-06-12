# Research: sources/distcc/bench/ProjectDefs.py

## Purpose
`ProjectDefs.py` is a declarative catalog of benchmark workloads. Importing it populates the global project registry with a variety of large open-source packages and their build-specific quirks.

## Important APIs/Data Structures
- Repeated `Project(...).register()` calls are the only API surface.
- Each entry can override `name`, `md5`, `build_subdir`, `configure_cmd`, `pre_build_cmd`, `build_cmd`, and `include_server_args`.
- The module mutates `Project.trees` indirectly as an import-time side effect.

## Control Flow
There is no function entry point. When the module is imported, it executes top to bottom, creating `Project` objects for packages such as GNU tools, Samba, Linux, Python, glibc, and others, then registering each one.

## Dependencies
- `Project` from `Project.py`.
- Availability of the external source archives referenced by URL.

## Integration Points
- `benchmark.py` imports this module specifically for its side effect of filling `trees`.
- Per-project overrides here determine how `Build.py` drives unpacking, configuration, and build commands.

## Risks
- URLs and checksums are old and likely to rot over time, making the benchmark suite fragile.
- Import-time mutation means partial import failures can leave an incomplete registry.
- Some definitions encode environment-specific workarounds that may no longer match modern toolchains.

## Test/Build Signals
The signal is whether `benchmark.py --list-projects` and actual benchmark runs can instantiate and use the registered set. Broken URLs, md5 mismatches, or invalid build commands surface only when specific projects are exercised.
