# Research: sources/gcc/gcc/m2/gm2-libs/config-host

## Purpose
Autoconf-generated host configuration script for the gm2 support libraries. It probes shell, compiler, headers, libc/libm functions, data types, and `select` calling conventions, then emits configuration results used to build the Modula-2 runtime support layer.

## Important APIs/Data Structures
Shell helper functions such as `as_fn_*` and `ac_fn_c_*` drive compilation, preprocessing, link, run, and header/function checks. The main outputs are preprocessor macros written into `confdefs.h`, including `HAVE_SELECT`, `SELECT_TYPE_ARG1/234/5`, `HAVE_*` function macros, `SIZEOF_LONG`, `HAVE_TIMEVAL`, and `HAVE_EXP10*`.

## Control Flow
The script initializes a portable Bourne-shell environment, normalizes tool behavior, discovers the host shell/compiler, then runs a long sequence of feature probes. Late in the file it performs the gm2-specific checks: it infers the `select` prototype, records available libc functions for gm2 wrappers, measures `sizeof(long)`, checks `struct timeval`, and links against `-lm` to detect `exp10` variants.

## Dependencies
Depends on a POSIX-like shell, standard text tools, a working C compiler/linker, system headers, and `libm`. The emitted macros assume downstream consumers include generated configuration headers when compiling gm2 runtime C sources.

## Integration Points
This script feeds the gm2 library build by defining the feature macros consumed by runtime bridge files such as `GSelective.c` and other host wrappers through generated headers like `gm2-libs-host.h`. Comments also note that results are processed by `tools-src/createUlmSys` to shape the runtime interface.

## Risks
It is generated and very large, so manual maintenance is fragile. Package metadata still references `ASCII.def 1.9.5`, which can mislead readers about scope. The visible `struct timeval` probe writes `#define HAVE_TIMEVAL 1` in both success and failure branches, which looks like a generated logic defect or at minimum a confusing signal.

## Test/Build Signals
Build signals are the feature probes themselves: successful compile/link/run checks define the expected macros. There are no dedicated tests here; confidence comes from `configure` completing and downstream gm2 runtime objects compiling with the generated host feature set.
