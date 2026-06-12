# Research: sources/gcc/gcc/valtrack.cc

## Purpose
This file implements RTL-level infrastructure for preserving debug value information when registers die or when values need to be propagated through `DEBUG_INSN`s. It tries to keep user variable locations meaningful even as optimization and register allocation invalidate the original storage.

## Important APIs/Data Structures
Major exported APIs are `propagate_for_debug`, `dead_debug_global_init`, `dead_debug_global_finish`, `dead_debug_local_init`, `dead_debug_local_finish`, `dead_debug_add`, and `dead_debug_insert_temp`. Important internal structures include `rtx_subst_pair`, `dead_debug_global_entry`, and the local/global tracking containers declared in `valtrack.h`. Key helpers are `cleanup_auto_inc_dec`, `propagate_for_debug_subst`, `dead_debug_global_find`, `dead_debug_global_insert`, `dead_debug_global_replace_temp`, `dead_debug_reset_uses`, `dead_debug_promote_uses`, and `debug_lowpart_subreg`.

## Control Flow
There are two related workflows. `propagate_for_debug` scans debug instructions between two RTL instructions in a basic block, temporarily installs `gen_lowpart_for_debug`, and rewrites matching locations using `simplify_replace_fn_rtx`; if propagation would make an expression too large, it emits a new debug bind and substitutes a debug expression instead. Separately, the dead-debug tracking path records uses of dead registers, optionally replaces them immediately from a global substitution table, and later promotes or resets them. `dead_debug_insert_temp` is the key recovery step: it collects all pending uses of a register, reconstructs either the register itself or the value assigned by a defining instruction, emits a debug temporary binding before or after the relevant instruction, rewrites uses to that temp, and schedules rescans.

## Dependencies
The file depends on GCC RTL internals, DF chains, bitmaps, register metadata, RTL iterators, and debug-expression constructors. It also uses instruction rescanning hooks and lowpart/subreg helpers that are specific to RTL correctness.

## Integration Points
This code integrates with optimization passes that manipulate RTL and still need accurate debug info. The local/global dead-debug APIs are meant to be called by passes that notice registers becoming dead across blocks, while `propagate_for_debug` supports localized substitution through debug instruction streams.

## Risks
Debug info preservation is semantically tricky because it must not introduce side effects or invalid RTL while still recovering useful source-level values. The file contains many conservative bailouts for calls, volatile expressions, partial hard-register updates, and multi-register cases. Incorrect substitution can silently produce misleading debug info rather than obvious functional failures.

## Test/Build Signals
The main signals are checked RTL builds, DWARF/debug-info regression tests, and successful rescans after transformations. There are no file-local selftests. Regressions usually show up as lost variable locations, malformed debug insns, or assertion failures during RTL verification.
