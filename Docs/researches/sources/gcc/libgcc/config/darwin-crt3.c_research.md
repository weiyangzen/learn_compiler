# Research: sources/gcc/libgcc/config/darwin-crt3.c

## Purpose
This file is a Darwin compatibility runtime for `atexit` and `__cxa_atexit`. It detects which system implementation is available, works around broken callback ordering on older macOS releases, and keeps libgcc-generated destructor registration semantics usable across OS generations.

## Important APIs/Data Structures
Functions: switch. Key structs/types: typedef struct _Sinfo_Node, struct one_atexit_routine, struct atexit_routine_list, struct atexit_routine_list * next;, struct one_atexit_routine r;, enum atexit_status, struct keymgr_atexit_list, struct atexit_routine_list *l;, struct atexit_data, struct atexit_data * aed = arg;, ... Notable macros/constants: CHECK_KEYMGR_ERROR(e), KEYMGR_ATEXIT_LIST.

## Control Flow
Initialization probes the host runtime in `get_globals`, classifies the available `atexit`/`__cxa_atexit` support, and caches that decision in keymgr-backed process-wide state. Registrations funnel through `atexit_common`, which either delegates directly to the system runtime or queues callbacks for wrapper replay; execution-time callback dispatch uses `run_routines` and `cxa_atexit_wrapper` to preserve registrations that happen during destructor execution.

## Dependencies
Direct includes: #include "tconfig.h", #include "tsystem.h", #include <dlfcn.h>, #include <stdbool.h>, #include <stdlib.h>, #include <string.h>. Depends on Darwin loader/runtime APIs (`dladdr`, `dlopen`, `_dyld_*`, Mach-O section lookup) and weakly-linked system support functions. Uses Darwin keymgr process-wide storage to synchronize destructor-registration compatibility state across the process.

## Integration Points
Compiler-generated code calls the exported helper symbol(s) directly when the backend decides an out-of-line runtime operation is required. It interposes on `atexit` and `__cxa_atexit` so C++ destructor registration from libgcc-compiled code behaves consistently even when the host system runtime is incomplete or buggy.

## Risks
CRT fragments are position-sensitive. Small prologue/epilogue mismatches or section-ordering changes can break process startup, constructor order, or interrupt/exit behavior. The compatibility layer depends on historical Darwin runtime behavior and private-ish coordination points like keymgr; OS-version differences are the main maintenance hazard.

## Test/Build Signals
There is no local self-test in the file; confidence comes from successful target-specific libgcc builds and whichever GCC runtime tests exercise the exported helper symbol(s).
