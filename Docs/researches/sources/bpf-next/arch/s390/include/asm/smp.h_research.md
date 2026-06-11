# Research: sources/bpf-next/arch/s390/include/asm/smp.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/smp.h`
Core SMP interface exposing lowcore-based `raw_smp_processor_id()`, SIGP-backed stop/yield helpers, CPU capacity/polarization hooks, and bringup/shutdown prototypes. Dependencies include processor/lowcore/machine/SIGP headers; the integration role is broad CPU orchestration, and `smp_stop_cpu()` is intentionally a non-returning busy-stop loop.
