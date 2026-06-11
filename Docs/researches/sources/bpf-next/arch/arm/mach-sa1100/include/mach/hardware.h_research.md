# Research: sources/bpf-next/arch/arm/mach-sa1100/include/mach/hardware.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/hardware.h`
Core SA1100 I/O mapping header establishing physical-to-virtual register translation via `io_p2v()`/`io_v2p()`, `__REG`, and `__PREG`, then pulling in `SA-1100.h`. This is the architectural anchor for all register accesses; risks are that `IOMEM()` semantics differ between normal and uncompress contexts, and every direct macro dereference depends on this exact mapping formula.
