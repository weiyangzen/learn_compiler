# Research: sources/bpf-next/arch/s390/kernel/head.S

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/head.S`
- Very early assembly bootstrap after low-level relocation: sets `init_task` and the initial kernel stack in lowcore, adjusts early SCLP VA handling, calls `startup_init`, then enters `start_kernel`.
- Integration role is the handoff from raw arch boot code into the C early-init path; if `start_kernel` ever returns, execution falls into a disabled-wait PSW panic path.
