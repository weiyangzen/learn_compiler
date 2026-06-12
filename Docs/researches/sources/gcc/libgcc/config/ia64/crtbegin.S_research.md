# Research: sources/gcc/libgcc/config/ia64/crtbegin.S

## Purpose
Implements the IA-64 crtbegin half of constructor/destructor registration, `__dso_handle` setup, and global destructor dispatch for ELF startup code.

## Important APIs/Data Structures
Important objects are `__CTOR_LIST__`, `__DTOR_LIST__`, `dtor_ptr`, `__dso_handle`, and `__do_global_dtors_aux`. The file also conditionally emits `.init_array`/`.fini_array` entries or raw `.init`/`.fini` fragments based on `HAVE_INITFINI_ARRAY_SUPPORT`.

## Control Flow
The data section seeds constructor and destructor lists with sentinels. For array-based startup it emits array entries; otherwise it appends a `.fini` fragment that calls `__do_global_dtors_aux`. That function optionally invokes `__cxa_finalize(__dso_handle)` in shared builds, then iterates destructor descriptors through function descriptors and GP restoration until the list terminator is reached.

## Dependencies
Depends on `auto-host.h`, the IA-64 ELF function-descriptor ABI, optional `__cxa_finalize`, and linker/CRT conventions for ctor/dtor list layout.

## Integration Points
Linked into executables and DSOs as startup support. It coordinates with `crtend.S`, `crti.S`, `crtn.S`, and the C++ runtime for local static destructor finalization.

## Risks
The code assumes IA-64 function descriptors, GP discipline, and exact list sentinel conventions. Startup ordering bugs or mismatched crt partners would produce lost destructors or incorrect GP restoration.

## Test/Build Signals
Build signals include support for both `.init_array`/`.fini_array` and legacy `.init`/`.fini` fragments. Runtime signals come from constructors/destructors firing in the expected order in static and shared IA-64 binaries.
