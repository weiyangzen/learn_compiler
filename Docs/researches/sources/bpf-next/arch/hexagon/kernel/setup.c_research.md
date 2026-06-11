# Research: sources/bpf-next/arch/hexagon/kernel/setup.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/setup.c`
Purpose: top-level architecture boot setup and `/proc/cpuinfo` support. Key items: sets fixed frequency defaults, installs VM event vector, detects simulator by probing memory after `_end`, copies external or built-in cmdline, parses early params, calls `setup_arch_memory()`, and optionally starts CPUs; `cpuinfo_op` prints a simple per-CPU model/BogoMips view. Dependencies/integration: uses `external_cmdline_buffer`, VM wrappers, time globals, mem init, and SMP start. Risks/study: early platform description is hard-wired rather than DT/firmware-derived.
