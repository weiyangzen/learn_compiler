# Research: sources/binutils-gdb/sim/ppc/vm.h

Source group: `group-000640-94977860359f`
Grouped report: `Docs/researches/groups/group-000640-94977860359f_research.md`

## `sources/binutils-gdb/sim/ppc/vm.h`
Public VM API for creating maps, translating effective addresses, reading/writing memory, fetching instructions, synchronizing context from registers, and invalidating TLBs. Study note: the comments spell out an important contract that buffer operations either abort through CPU/interrupt machinery when `processor` is non-NULL or return short counts otherwise.
