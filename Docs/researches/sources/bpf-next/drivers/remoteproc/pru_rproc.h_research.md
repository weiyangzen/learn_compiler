# Research: sources/bpf-next/drivers/remoteproc/pru_rproc.h

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/pru_rproc.h`
- Purpose: PRU firmware interrupt-map ABI definitions shared between PRU loader and firmware producers.
- Important symbols/config: `struct pruss_int_map` encodes event/channel/host routing; `struct pru_irq_rsc` is packed section header for `.pru_irq_map` with `type`, `num_evts`, and trailing map entries.
- Dependencies/integration: parsed by `pru_rproc.c` and then converted into Linux IRQ mappings against PRUSS INTC.
- Risks/study notes: this is effectively firmware-driver ABI; size/layout/packing changes would break section parsing.
