# Research: sources/gcc/gcc/testsuite/ada/acats-4/run_acats.sh

## Purpose
This wrapper prepares the GCC object-tree Ada environment for ACATS-4 and then transfers execution to the ACATS-4 runner.

## Important APIs/data structures
- It uses the same environment-variable setup pattern as the ACATS-2 and ACATS-3 wrappers: `PATH`, `ADA_INCLUDE_PATH`, `ADA_OBJECTS_PATH`, `LD_LIBRARY_PATH`, `ROOT`, and `BASE`.
- The shell-level `which()` helper and generated host wrappers `host_gnatchop` and `host_gnatmake` are the key operational artifacts.

## Control flow
The script ensures it was started from the harness, locates host Ada tools, points environment variables at the freshly built runtime and tools, validates required files exist, generates host-tool wrapper scripts that clear target runtime variables, applies a 16 MB stack limit, and `exec`s `run_all.sh`.

## Dependencies
Its dependencies match the earlier wrappers: a built GCC/GNAT object tree, DejaGnu-provided `testdir`, and standard shell commands.

## Integration points
The wrapper is generation-specific only in where it hands off. The downstream `run_all.sh` for ACATS-4 uses Ada 2012 mode and additional helper-object mappings beyond ACATS-3.

## Risks
The same cross/host environment hazards apply here. Because the wrapper itself is shared in content with other generations, mistakes tend to affect all ACATS wrapper invocations uniformly.

## Test/build signals
Immediate signals are early failure messages for missing runtime or tool binaries. Otherwise the meaningful results come from the delegated ACATS-4 runner.
