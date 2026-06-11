# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_global_conf_regs.h

Source group: `group-001005-ade6925e20c1`
Grouped report: `Docs/researches/groups/group-001005-ade6925e20c1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_global_conf_regs.h`
- Auto-generated address map for `PSOC_GLOBAL_CONF`, exposing the full MMIO layout of the PSOC global control block.
- The register ranges reveal major subsystems: early boot/reset control, large scratchpad and semaphore arrays, interrupt/status/debug windows, SPI/QSPI boot helpers, strap and pad configuration arrays, isolation and ASIF/APB blocks, scrambler/ADC controls, terminate-read and mem-copy engines, AXI split/drain logic, and final ECO/DFT controls.
- This file is the address-side companion to `psoc_global_conf_masks.h`. Study notes: the heavy use of numbered arrays (`SCRATCHPAD_*`, `PAD_*`, `ADC_*`) suggests code should generate indices rather than hardcode single registers. Main risk is maintainability: the space is huge, names are long and similar, and a wrong register choice can affect boot, power/isolation, or systemwide routing rather than a local peripheral.
