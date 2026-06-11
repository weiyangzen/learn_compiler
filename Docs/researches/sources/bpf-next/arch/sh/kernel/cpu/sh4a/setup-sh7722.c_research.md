# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7722.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7722.c`
Large SH7722 bring-up file covering DMA engine topology, SCIF ports with `sh7722_sci_port_ops`, RTC, USB function, I2C, UIO multimedia blocks, timers, SIU audio, device registration, interrupt tables, and URAM NUMA-style bootmem setup. Key configuration lives in `sh7722_dmae_slaves`, channel tables, device arrays, `intc_desc`, and `plat_mem_setup()` registering node 1 at `0x055f0000-0x05610000`. Dependencies span DMA engine core, serial, UIO, timers, SIU, clock/event helpers, and many SoC headers. Main risks are static DMA request IDs and interrupt vectors, plus the fact that several UIO and SIU resources depend on external memory reservation and driver interpretation.
