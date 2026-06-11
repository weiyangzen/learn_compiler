# Research: sources/binutils-gdb/sim/ppc/sim_calls.c

Source group: `group-000640-94977860359f`
Grouped report: `Docs/researches/groups/group-000640-94977860359f_research.md`

## `sources/binutils-gdb/sim/ppc/sim_calls.c`
Adapter layer from generic `sim_*` hooks to psim: open/load/create inferior, resume/stop, memory access, info reporting, command dispatch, host I/O bridging, and error plumbing. Important globals are `simulator`, `root_device`, and `callbacks`; risks include singleton state leaks on reopen, a fixed 1024-byte `vsprintf` in `sim_io_printf_filtered`, and heavy dependence on callback semantics for correctness.
