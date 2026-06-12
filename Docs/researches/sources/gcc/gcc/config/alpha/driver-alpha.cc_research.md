# Research: sources/gcc/gcc/config/alpha/driver-alpha.cc

## Purpose
This driver helper implements Alpha host-side detection for `-mcpu=native` and `-mtune=native`. It converts runtime CPU feature probes into concrete GCC option strings consumed by the driver spec engine.

## Important APIs/Data Structures
- `host_detect_local_cpu(int argc, const char **argv)` is the only exported entry point.
- Local `cpu_types[]` maps `implver` family IDs and `amask` feature masks to GCC CPU names such as `ev4`, `ev5`, `ev56`, `pca56`, `ev6`, and `ev67`.
- Uses Alpha builtins `__builtin_alpha_implver()` and `__builtin_alpha_amask(~0L)` to query the host processor.
- Returns a newly concatenated spec fragment through `concat("-m", argv[0], "=", cpu, NULL)`.

## Control Flow
- The function first validates that at least one argument exists and that it is either `"cpu"` or `"tune"`.
- It probes the host processor, then scans `cpu_types[]` in priority order until both the family and required feature subset match.
- If a match is found, it emits `-mcpu=<name>` or `-mtune=<name>`; otherwise it returns `NULL` so the original native option is discarded.

## Dependencies
- Includes `config.h`, `system.h`, `coretypes.h`, and `tm.h`, but relies most directly on Alpha builtins and GCC string helper `concat`.
- Designed to be called from GCC driver spec processing, not from the compiler proper.

## Integration Points
- `alpha/linux.h` advertises this function through `EXTRA_SPEC_FUNCTIONS` and wires it into `DRIVER_SELF_SPECS` with `%:local_cpu_detect(...)`.
- The recognized CPU names must stay aligned with backend option parsing and Alpha processor models elsewhere in the target.

## Risks
- Host detection only makes sense when the compiler is executing on real Alpha hardware; the Linux target header guards its exposure accordingly.
- The table is conservative and returns `NULL` for unknown families or feature combinations, which avoids wrong tuning but can degrade user expectations for `native`.
- Ordering matters because more capable EV6-family processors are matched before weaker subsets.

## Test/Build Signals
- Successful use is visible indirectly in driver tests that expand `-mcpu=native` or `-mtune=native` into explicit options.
- A build signal is that the file compiles only when Alpha builtins are available for the host-side toolchain configuration that enables this path.
