# Research: sources/bpf-next/tools/perf/util/machine.h

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/machine.h`
- Purpose: public API and core `struct machine` / `struct machines` definitions.
- Important symbols/config:
  - `HOST_KERNEL_ID` and `DEFAULT_GUEST_KERNEL_ID` identify host vs guest machines.
  - `struct machine` stores thread tree, DSOs, kernel maps, env, parallelism, per-CPU current TIDs, cached lock/sched text ranges, and guest/host metadata.
  - Exposes event handlers, machine/machines lifecycle, callchain and mem resolution APIs, DSO/map iteration, kernel map creation, and helpers like `machine__kernel_ip()`.
- Dependencies: `maps.h`, `dsos.h`, `threads.h`, plus many forward declarations.
- Integration role: the central contract other perf subsystems use to create machines, process records, and resolve addresses.
- Risks: header exposes a large mutable struct, so many subsystems can couple directly to internal fields.
- Study notes: the inline helpers around kernel maps and cpumode are used heavily across perf; memorize those first.
