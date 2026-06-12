# Research: sources/gcc/libgcc/unwind-arm-common.inc

## Purpose
This include file provides the ARM EABI/C6X-specific unwinder implementation used by libgcc when the ABI is driven by `.ARM.exidx` exception index tables instead of DWARF FDEs. It handles table lookup, phase 1 handler search, phase 2 cleanup/handler transfer, forced unwinding, backtrace support, and the common ARM personality routine logic that interprets ARM exception tables.

## Important APIs/Data Structures
- `__EIT_entry`, `EHT16`, and `EHT32` model exception index entries and compact descriptor records.
- `_Unwind_Control_Block` is used as the per-exception cache via macros such as `UCB_PR_ADDR`, `UCB_SAVED_CALLSITE_ADDR`, and `UCB_FORCED_STOP_FN`.
- `search_EIT_table`, `get_eit_entry`, `unwind_phase2`, `unwind_phase2_forced`, `__gnu_Unwind_RaiseException`, `__gnu_Unwind_Resume`, `__gnu_Unwind_Backtrace`, and `__gnu_unwind_pr_common` are the main entry points.
- FDPIC-only helpers detect signal trampolines and track function descriptor/GOT state.

## Control Flow
- `get_eit_entry` normalizes the return address, finds the matching exidx entry, resolves the real exception table header, and caches the personality routine address in the UCB.
- `__gnu_Unwind_RaiseException` performs phase 1 by repeatedly calling the resolved personality routine in `_US_VIRTUAL_UNWIND_FRAME` mode until `_URC_HANDLER_FOUND`.
- `unwind_phase2` replays frames, calls the cached personality in `_US_UNWIND_FRAME_STARTING`, and restores registers when `_URC_INSTALL_CONTEXT` is returned.
- Forced unwinds go through `unwind_phase2_forced`, which interleaves stop-callback execution with personality cleanup handling.
- `__gnu_unwind_pr_common` interprets compact ARM descriptors, recognizes cleanup/catch/exception-specification cases, and either records a barrier, installs a landing pad, or continues virtual unwinding.

## Dependencies
- Includes `unwind.h` plus target headers (`tconfig.h`, `tsystem.h`).
- Relies on weak C++ runtime hooks such as `__cxa_begin_cleanup`, `__cxa_type_match`, and `__cxa_call_unexpected`.
- Uses target VRS helpers and optional SystemTap probe support via `_Unwind_DebugHook`.

## Integration Points
- Consumed by ABI-specific unwind entry files rather than compiled standalone.
- Bridges low-level ARM unwind descriptors to the generic `_Unwind_*` API surface expected by language runtimes.
- FDPIC paths integrate with loader-provided function descriptors and GOT discovery.

## Risks
- Heavy reliance on cached UCB fields means subtle corruption can misdirect resumes or forced-unwind callbacks.
- The code intentionally treats some missing EH metadata as end-of-stack or failure; mixed EH/non-EH binaries can therefore degrade into partial unwinds.
- Signal trampoline and FDPIC detection depend on instruction pattern matching, which is ABI-sensitive.

## Test/Build Signals
- Compiled only for ARM-style unwinder builds that include this `.inc`.
- Conditional code paths are gated by `__FDPIC__`, `HAVE_SYS_SDT_H`, and weak C++ runtime symbol availability.
- Build health depends on matching target-specific register-state structures and personality routine declarations.
