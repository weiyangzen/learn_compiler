# Research: sources/gcc/gcc/m2/mc-boot/Gwrapc.h

## Purpose
wrapc.def provides access to more of the C library. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `wrapc_strtime`, `wrapc_filesize`, `wrapc_fileinode`, `wrapc_filemtime`, `wrapc_getrand`, `wrapc_getusername`, `wrapc_getnameuidgid`, `wrapc_signbit`, `wrapc_signbitf`, `wrapc_signbitl`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`.

## Control Flow
The header does not execute logic by itself. Its control-flow role is to define the callable surface and data types that other bootstrap translation units follow at runtime.

## Dependencies
C/C++ dependencies are visible through `config.h`, `system.h`, `stdbool.h`, `GSYSTEM.h`.

## Integration Points
It also serves as runtime support that generated or bootstrap code can call without depending directly on platform C library details.

## Risks
Platform wrapper declarations can drift from the host ABI, especially around enum values, file metadata widths, and terminal-control constants.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface. Build sensitivity is visible through headers such as `config.h`, `system.h`, `stdbool.h`, `GSYSTEM.h`.
