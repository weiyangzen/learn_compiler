# Research: sources/bpf-next/arch/powerpc/platforms/microwatt/smp.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/microwatt/smp.c`
Purpose: SMP bootstrap for Microwatt using XICS plus a simple SYSCON CPU-control register.

Important symbols/configuration: `microwatt_smp_ops`, hard-coded `SYSCON_BASE/LENGTH` and `SYSCON_CPU_CTRL`, `microwatt_init_smp()` which early-ioremaps SYSCON, counts CPUs, patches instructions at `KERNELBASE`, enables secondary CPUs, and waits for `__secondary_hold_acknowledge`.

Dependencies: early ioremap, XICS SMP probe/setup, PowerPC opcode macros, `smp_generic_kick_cpu`, global secondary-hold symbols.

Integration role: platform-specific piece that actually releases additional Microwatt CPUs before generic SMP code takes over.

Risks: hard-coded SYSCON address is marked `XXX get from device tree`. Writing bootstrap instructions to address 0/`KERNELBASE` is highly sensitive. Timeout is fixed and only logs via missing ack behavior implicitly.

Study notes: this file is the clearest platform-specific hardware contract for Microwatt beyond XICS.
