# Research: sources/binutils-gdb/gprofng/libcollector/hwprofile.h

Source group: `group-000460-51dd3b594080`
Grouped report: `Docs/researches/groups/group-000460-51dd3b594080_research.md`

## `sources/binutils-gdb/gprofng/libcollector/hwprofile.h`
Purpose: Define HWC packet layouts and architecture-specific macros for manipulating `ucontext_t` program-counter/frame-pointer/stack-pointer state.

Important symbols/configuration:
- `Hwcntr_packet`: base packet with `Common_packet`, `tag`, `interval`.
- `MHwcntr_packet`: extended packet adding data/instruction addresses, physical addresses, page sizes, lgroups, latency, data source.
- Architecture macros:
  - `CONTEXT_PC`, `CONTEXT_FP`, `CONTEXT_SP`
  - `SETFUNCTIONCONTEXT(ucp, funcp)`
- Supported arch branches in this file:
  - `ARCH(SPARC)`
  - `ARCH(Intel)` with `WSIZE(64|32)`
  - `ARCH(Aarch64)`
  - `ARCH(RISCV)`

Dependencies:
- `data_pckts.h`
- arch selection macros such as `ARCH()` and `WSIZE()` from broader build headers.

Integration role:
- ABI-facing definition of the hardware-counter data format written by `hwprofile.c`.
- Supplies the context fabrication macros used to create synthetic frames for special HWC events.

Risks:
- Correctness depends on exact register numbering/layout per architecture; this is highly ABI-sensitive.
- The AArch64 indices (`15`, `14`, `13`) and RISC-V use of `__gregs` assume specific libc/kernel `ucontext_t` layouts.

Study notes:
- This header is the key binary-format reference for HWC records in this subset.
- Extended packet fields imply support for memory-operation attribution even if not fully populated in the visible source.
