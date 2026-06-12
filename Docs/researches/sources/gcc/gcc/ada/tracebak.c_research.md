# Research: sources/gcc/gcc/ada/tracebak.c

## Purpose
This file provides low-level backtrace collection for GNAT. It selects between target-specific unwinders, GCC EH unwinding, frame-layout walking, or a dummy fallback to implement `__gnat_backtrace`.

## Important APIs/data structures
- The exported API is `__gnat_backtrace(void **array, int size, void *exclude_min, void *exclude_max, int skip_frames)`.
- Key generic data structures are per-target `struct layout` frame descriptions and, for EH-based unwinding, `uw_data_t` plus `trace_callback`.
- Build-time macros such as `USE_GCC_UNWINDER`, `USE_GENERIC_UNWINDER`, `FRAME_OFFSET`, `PC_ADJUST`, `STOP_FRAME`, and `BASE_SKIP` encode ABI assumptions.
- Uses runtime task locks via `Lock_Task`/`Unlock_Task` where platform-specific code needs them.

## Control flow
- The file first chooses a target strategy with extensive preprocessor dispatch for Win64 SEH, Darwin, x86, PPC, ARM, SPARC, QNX, ia64, and others.
- EH-based mode calls `_Unwind_Backtrace`, skipping requested frames, excluding an address range, and storing PCs adjusted back to call sites.
- Generic mode retrieves a starting frame with `__builtin_frame_address`, optionally forces a call to stabilize frame layout, then walks linked frames until stop conditions fail.
- If neither unwinder is enabled, the dummy implementation returns zero entries.

## Dependencies
- Includes `runtime.h` or `config.h`/`system.h`, and optionally `windows.h`, `vxWorks.h`, `version.h`, `unwind.h`, or `uwx.h`.
- Depends on GCC/libgcc unwind support when `USE_GCC_UNWINDER` is active.
- Assumes target ABI details are correct for frame chaining and return-address adjustment.

## Integration points
- Used by Ada `System.Traceback` and related runtime exception/reporting machinery.
- The GCC-interface makefile compiles `tracebak.o` specially with `$(NO_OMIT_ADAFLAGS)` to preserve frame pointers on targets that need the generic unwinder.

## Risks
- Generic unwinding is only as good as the encoded ABI assumptions; optimizer changes or missing frame pointers can invalidate it.
- Some target branches stop at incomplete or heuristic conditions, so traces can truncate or misidentify return addresses.
- The file intentionally returns no traceback under SJLJ exceptions in EH mode.
- Manual maintenance burden is high because each new architecture or ABI change can require tuning macro definitions and stop conditions.

## Test/build signals
- `sources/gcc/gcc/ada/gcc-interface/Makefile.in` has a dedicated rule for `tracebak.o` with a comment explaining frame-pointer preservation.
- `Makefile.rtl` includes `tracebak.o` in `LIBGNAT_OBJS`.
- There are no direct tests here; build flags and successful exception/backtrace behavior on each target are the practical signals.
