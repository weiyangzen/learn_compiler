# Research: sources/gcc/gcc/lra.h

## Purpose
`lra.h` is the small public interface between the Local Register Allocator and the rest of GCC. It exposes the main pass entry points plus one inline helper for querying a pseudo's allocno class.

## Important APIs/Data Structures
- `extern bool lra_simple_p`: global policy flag indicating that IRA marked the current function as too large for full LRA heuristics, so LRA should use simpler algorithms.
- `inline enum reg_class lra_get_allocno_class (int regno)`: ensures register info is resized, then returns `reg_allocno_class(regno)`.
- `extern rtx lra_eliminate_regs (rtx, machine_mode, rtx)`: elimination hook exported from the LRA implementation set.
- `extern void lra (FILE *, int)`: major LRA pass driver.
- `extern void lra_init_once (void)` / `lra_finish_once (void)`: process-wide setup and teardown hooks for shared LRA tables.

## Control Flow
This header has no runtime algorithm of its own. Its only inline behavior is `lra_get_allocno_class`, which first calls `resize_reg_info()` to guarantee backing arrays exist and then returns the allocno class for the requested pseudo. All other declared functions are implemented elsewhere and are intended to be called by pass orchestration code.

## Dependencies
- Relies on GCC register-allocation globals and helpers such as `resize_reg_info()` and `reg_allocno_class()`.
- Uses GCC RTL types like `rtx` and `machine_mode`, so it depends on inclusion from translation units that already have the normal GCC core types available.

## Integration Points
- Included by other GCC passes that need to invoke LRA or query its simplified-mode flag.
- Serves as the stable declaration boundary between `lra.cc` and the rest of the register-allocation pipeline.

## Risks
- The interface is intentionally thin, so misuse usually means calling LRA entry points at the wrong stage rather than API complexity inside the header.
- `lra_get_allocno_class` assumes the surrounding compilation state has valid register metadata; calling it outside the expected register-allocation lifecycle would surface as global-state misuse rather than a local header bug.

## Test/Build Signals
- Build signal is straightforward: the header compiles if GCC's register-allocation types and declarations are in scope.
- Runtime signal is indirect: correct integration is reflected by successful LRA execution and valid allocno-class queries in callers.
