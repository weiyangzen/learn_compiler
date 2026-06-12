# Research: sources/gcc/gcc/m2/mc-boot-ch/Gm2rtsdummy.cc
## Purpose
This file is a compatibility shim that lets bootstrap-built code reference `M2RTS_RegisterModule` while actually forwarding registration to `m2pim_M2RTS_RegisterModule`.

## Important APIs/Data Structures
It defines callback typedefs `proc_con` and `proc_dep`, declares the real target `m2pim_M2RTS_RegisterModule`, and exports `M2RTS_RegisterModule(char *modulename, char *libname, proc_con init, proc_con fini, proc_dep dependencies)`.

## Control Flow
Control flow is a single forwarding call: the local wrapper casts the two name pointers to `void *` and passes all callbacks through unchanged.

## Dependencies
This file intentionally avoids wider runtime headers and depends only on the external symbol `m2pim_M2RTS_RegisterModule`.

## Integration Points
The comment explains the intended integration: bootstrap tool `mc` builds against a null-path `m2pim` library but later links against an installed library. This wrapper absorbs the ABI mismatch for static scaffolding builds.

## Risks
The file is only valid if the forwarded symbol is present at link/load time. Because it uses raw `void *` casts for module and library names, type safety is intentionally absent. The comment says the path is not normally used in `mc`, so regressions could go unnoticed.

## Test/Build Signals
The strongest build signal is link success against an installed `m2pim` runtime. There are no runtime checks or tests in the file.
