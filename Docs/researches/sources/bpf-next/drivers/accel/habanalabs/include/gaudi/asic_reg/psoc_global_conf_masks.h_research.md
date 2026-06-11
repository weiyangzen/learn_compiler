# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_global_conf_masks.h

Source group: `group-000995-1223cdf212cc`
Grouped report: `Docs/researches/groups/group-000995-1223cdf212cc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_global_conf_masks.h`
Auto-generated bitfield-mask header for the `PSOC_GLOBAL_CONF` block; unlike the `_regs.h` companion, this file defines field layout rather than register addresses. Important content covers boot sequencing and FSM state, PCIe/PRSTN/SPIMEM enablement, trace and ETR control, scratch/semaphore/status words, interrupt summaries, memory-repair flow, reset configuration, pad configuration, ADC configuration, and strap-pin decoding. Dependencies are the matching `psoc_global_conf_regs.h` offsets plus MMIO read/modify/write helpers. Integration role is central: callers combine these `*_SHIFT`/`*_MASK` macros with the register offsets to build safe field updates and status decodes. Risks/study notes: many fields use single-bit enables but some pack multiple semantic bits into one register; naming is regular enough to script against, but typo-level mistakes would silently program wrong hardware state.
