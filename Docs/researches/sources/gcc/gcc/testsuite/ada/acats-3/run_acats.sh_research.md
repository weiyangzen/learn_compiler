# Research: sources/gcc/gcc/testsuite/ada/acats-3/run_acats.sh

## Purpose
This script is the ACATS-3 entry wrapper. It prepares the build-tree Ada environment exactly like the ACATS-2 wrapper and then transfers control to the generation-specific `run_all.sh`.

## Important APIs/data structures
- Core state lives in shell variables such as `testdir`, `BASE`, `PATH`, `ADA_INCLUDE_PATH`, `ADA_OBJECTS_PATH`, and `LD_LIBRARY_PATH`.
- The compatibility `which()` function and the generated `host_gnatchop` and `host_gnatmake` wrapper scripts are the key helper mechanisms.

## Control flow
It validates that the harness set `testdir`, resolves host Ada tools, points the environment at the object-tree runtime and tools, verifies the expected build artifacts exist, writes wrapper scripts that clear target-specific Ada variables for host invocations, caps stack size, and `exec`s `run_all.sh`.

## Dependencies
The script depends on the same GCC build-tree layout and shell utilities as the ACATS-2 variant, plus a DejaGnu-driven launch path through `make check` or `make check-ada`.

## Integration points
Its integration role is identical to the ACATS-2 wrapper, but it hands off to the ACATS-3 runner, which selects Ada 2005 flags and a broader set of C interop helpers.

## Risks
The risks are the same as the earlier generation: shell portability problems, incorrect host-tool discovery, or environment leakage between host and target tools. Because the file is byte-identical to the other wrapper generations, fixes or regressions propagate uniformly.

## Test/build signals
Early exits for missing `gnatlib` or `gnattools` indicate setup failure. Otherwise the signal is simply that the ACATS-3 runner starts successfully and emits its own logs and summaries.
