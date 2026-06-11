# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-prph.h

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-prph.h`
- Purpose: large register map for peripheral/internal device address space, especially power management, scheduler, FIFO, debug, reset, OTP, and various device-family-specific control registers.
- Important symbols: `APMG_*`, `DEVICE_SET_NMI_*`, `UREG_*`, `SCD_*`, FIFO/debug monitor registers, WFPM/CNVI/CNVR IDs, reset/doorbell bits, top-level helper macros extracting hardware ID fields.
- Dependencies: Linux bitfield macros; consumed by transport/IO/scheduler/NVM code.
- Integration role: hardware register vocabulary shared across the driver; many runtime decisions in other files are direct register writes/reads using these constants.
- Risks/study notes: addresses span multiple internal blocks and family revisions in one header; comments distinguish shared vs PRPH vs indirect spaces, which is critical because the same numeric offset can mean different access paths.
