# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_rtr0_ctrl_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_rtr0_ctrl_regs.h`
Purpose: router-control MMIO map for `DCORE0_RTR0_CTRL`.  
Important symbols/configuration: includes memory-map selection, read/write rate limiters for memory/PCI/SRAM, SRAM and MEM regulator (`RGL_*`) configuration with expected latency/tokens/IDs/watchdogs, and RAZWI decode-error address/set registers.  
Dependencies/integration/risk/study notes: integrates traffic shaping and decode/error handling for router memory paths. Risk is performance or fault-behavior regression if tokens, latencies, or RAZWI error-response registers are misprogrammed.
