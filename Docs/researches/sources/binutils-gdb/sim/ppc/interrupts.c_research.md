# Research: sources/binutils-gdb/sim/ppc/interrupts.c

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/interrupts.c`
- Purpose: implements synchronous exception handling and asynchronous hardware interrupt delivery for the PPC simulator.
- Important symbols: `interrupt_msr`, `interrupt_srr1`, `perform_oea_interrupt`; synchronous handlers such as `data_storage_interrupt`, `program_interrupt`, `system_call_interrupt`; async path via `deliver_hardware_interrupt`, `schedule_hardware_interrupt_delivery`, `external_interrupt`, `decrementer_interrupt`.
- Dependencies: `cpu.h`, `idecode.h`, `os_emul.h`, event queue APIs, many MSR/SRR/DSISR/DAR register macros.
- Integration role: central interrupt/exception engine bridging CPU execution, OS emulation, and event-driven device interrupts.
- Notable behavior: user/virtual environments usually translate faults into `cpu_error` or OS-emulation syscalls, while operating environment performs full OEA state save and vector dispatch.
- Risks/study notes: many switch arms intentionally fall through after calling `cpu_error`/`cpu_restart`, so understanding that those likely do not return is essential; external interrupts are level-sensitive while decrementer interrupts are edge-like and one-shot.
