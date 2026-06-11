# Research: sources/bpf-next/arch/mips/kernel/rtlx-mt.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/rtlx-mt.c`
Purpose: MIPS MT/APRP RTLX transport initialization and interrupt plumbing for communication with the service processor/AP side.

Important symbols/configuration: `rtlx_module_init/exit`, `rtlx_interrupt`, `rtlx_dispatch`, `_interrupt_sp`, `rtlx_irq_num`, character-device registration per channel.

Dependencies/integration: Requires `cpu_has_mipsmt`, reserved TCs (`aprp_cpu_index()`), device creation in `mt_class`, VPE notifications, vectored interrupts (`cpu_has_vint`), and shared RTLX channel waitqueues from `rtlx.c`.

Risks: Interrupt handler can run before full init; only vectored-interrupt CPUs are supported; cleanup on partial device creation failure is manual.

Study notes: This is the platform/interrupt half; shared-memory channel protocol and file ops live in `rtlx.c`.
