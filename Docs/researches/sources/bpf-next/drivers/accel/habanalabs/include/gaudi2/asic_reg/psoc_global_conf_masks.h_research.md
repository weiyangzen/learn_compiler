# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_global_conf_masks.h

Source group: `group-001005-ade6925e20c1`
Grouped report: `Docs/researches/groups/group-001005-ade6925e20c1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_global_conf_masks.h`
- Auto-generated bitfield map for the very large `PSOC_GLOBAL_CONF` block; this is a central SoC-control header rather than a single-function peripheral.
- Important content spans boot sequencing and reset causes, PCIe/PRSTN control, scratchpads/semaphores, interrupt aggregation, SPI/QSPI boot/DMA/write-without-open flows, pad mux/default/voltage config, isolation controls, ASIF/APB request-response machinery, ADC sampling/STM controls, memory copy engine, AXI split/override settings, scrambler configuration, drain/terminate-read controls, and many platform bring-up/debug hooks.
- Integration role is broad system orchestration for the Gaudi2 PSOC environment, with `psoc_global_conf_regs.h` providing addresses. Risks are correspondingly high: many fields are security-, boot-, or reset-sensitive; several registers encode masks and status in the same word; repeated arrayed resources (scratchpad, semaphore, pad cfg) invite indexing mistakes; and the header is too broad to safely treat without strict register-by-register discipline.
