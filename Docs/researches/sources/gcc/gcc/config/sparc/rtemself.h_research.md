# Research: sources/gcc/gcc/config/sparc/rtemself.h

## Purpose
This header adapts the SPARC ELF target to RTEMS by overriding OS builtins and restoring the default GCC link-sequence handling.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS` override defining `__rtems__`, `__USE_INIT_FINI__`, and optional LEON erratum fix macros.
- `LINK_GCC_C_SEQUENCE_SPEC` reset to default behavior.

## Control Flow
At preprocessing time, the target publishes RTEMS-specific and erratum-related builtins based on runtime flags such as `sparc_fix_b2bst`, `sparc_fix_gr712rc`, `sparc_fix_ut700`, and `sparc_fix_ut699`. The remaining effect is driver-side: by undefining `LINK_GCC_C_SEQUENCE_SPEC`, the target falls back to the generic GCC library sequence.

## Dependencies
It depends on SPARC backend globals controlling erratum workarounds and on generic RTEMS toolchain expectations around init/fini handling.

## Integration Points
This is an OS overlay used on top of SPARC ELF configurations for RTEMS targets. The builtin macros allow application code to conditionally compile around hardware errata and RTEMS runtime behavior.

## Risks
The erratum-related builtins must stay synchronized with the actual workaround flags; otherwise code may compile with the wrong assumptions. Because the file is small, most issues would surface as incorrect conditional compilation rather than internal compiler failures.

## Test/Build Signals
Good signals are preprocessor tests for RTEMS and erratum macros and target-option tests confirming the right builtins appear when workaround flags are enabled. Link tests also confirm the default library sequence is acceptable for RTEMS.
