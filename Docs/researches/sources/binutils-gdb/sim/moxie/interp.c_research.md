# Research: sources/binutils-gdb/sim/moxie/interp.c

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/moxie/interp.c`
- Purpose: full interpreter for the Moxie target, including instruction decode/execute loop, register accessors, simulator open/create logic, simple syscall handling, and optional DTB loading.
- Important symbols/config: global `cpu` union stores architectural state outside `SIM_CPU`; `sim_engine_run` decodes three instruction forms inline; `MOXIE_TRACE_INSN` emits register-rich traces; `load_dtb` writes a device tree blob at `0xE0000000`; `sim_open` sets big-endian mode and two memory regions.
- Dependencies: generic sim core memory APIs, `target-newlib-syscall.h`, `sim-io`, BFD entrypoint, and `moxie-sim.h` for per-CPU arch-data PC access.
- Integration role: unlike the generated MN10300 path, this is a self-contained handwritten interpreter that directly implements ISA semantics and startup ABI argument placement.
- Risks: state is split between global `cpu.asregs` and `CPU_ARCH_DATA`, with PC accessors using the latter while execution mostly uses the former; this dual-state model is easy to desynchronize. Several host interactions allocate buffers on demand for syscalls, and some error handling only comments “FIXME - set errno”.
- Study notes: the function bodies for `jsr/jsra/ret/swi` show the calling convention and simulator ABI most clearly; branch offsets and endianness helpers are worth checking first when debugging control-flow issues.
