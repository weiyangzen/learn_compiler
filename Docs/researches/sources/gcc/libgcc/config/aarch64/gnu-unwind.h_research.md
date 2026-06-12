# Research: sources/gcc/libgcc/config/aarch64/gnu-unwind.h

## Purpose
This header reserves the GNU/Hurd-specific AArch64 unwind hook location but does not yet implement fallback signal-frame unwinding.

## Important APIs/Data Structures
Its only substantive action is including `config/aarch64/aarch64-unwind.h`. The remaining content is a guarded TODO comment under `#ifndef inhibit_libc`.

## Control Flow
There is no runtime control flow; the file is currently a stub.

## Dependencies
It depends on the common AArch64 unwind extension header and on the build selecting this file as the target OS unwind overlay.

## Integration Points
It gives GNU/Hurd AArch64 builds access to PAC/GCS/ZA-aware generic unwind helpers even though no Hurd-specific signal fallback exists yet.

## Risks
The obvious risk is missing functionality: unwinding through Hurd signal trampolines on AArch64 is not implemented here.

## Test/Build Signals
Build success simply confirms the header compiles as an empty overlay. A negative runtime signal is the absence of Hurd-specific fallback unwinding beyond what generic DWARF data provides.
