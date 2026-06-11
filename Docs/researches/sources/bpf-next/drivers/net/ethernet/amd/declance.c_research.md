# Research: sources/bpf-next/drivers/net/ethernet/amd/declance.c

Source group: `group-002386-a482205d3fbf`
Grouped report: `Docs/researches/groups/group-002386-a482205d3fbf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/declance.c`
Purpose/integration: DECstation LANCE driver spanning three hardware forms (`ASIC_LANCE`, `PMAD_LANCE`, `PMAX_LANCE`), with custom copy routines for odd DMA/halfword layouts, TC-bus and platform probing, shared-memory init-block/ring management, multicast timer retry, and optional IOASIC DMA-error IRQ handling. It integrates through both a `tc_driver` and ad hoc platform probing.
Risks/study notes: The `lib_ptr`/`rds_ptr`/`tds_ptr` offset macros encode hardware-type-specific padding rules and are the key to understanding the file; mistakes there would silently corrupt descriptor access. As in other legacy LANCE drivers, open paths start the queue before `request_irq()`, and the module init path does not strongly report “no platform device found” if TC driver registration succeeded.
