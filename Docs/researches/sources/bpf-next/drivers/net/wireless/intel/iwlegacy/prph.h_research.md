# Research: sources/bpf-next/drivers/net/wireless/intel/iwlegacy/prph.h

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/prph.h`
- Purpose: defines internal peripheral-register layout and scheduler/bootstrap/power-management constants for legacy devices.
- Important symbols/configuration: APMG power regs, BSM bootstrap loader regs (`BSM_WR_*`, `BSM_DRAM_*`, `BSM_SRAM_LOWER_BOUND`), and 4965 scheduler registers/offsets (`IL49_SCD_*`, `SCD_WIN_SIZE`, translation table/context offsets). Comments document the firmware boot flow and scheduler modes.
- Dependencies/integration: used via indirect peripheral access (`HBUS_TARG_PRPH_*` from `csr.h`), with `common.h` providing the MMIO wrappers. It underpins firmware loading, resume/save-restore, and HT aggregation queue setup.
- Risks/study notes: many semantics live only in comments, especially BSM boot sequencing and scheduler SRAM initialization. This header is effectively firmware/hardware ABI documentation; incorrect offsets, masks, or queue-mode assumptions would corrupt bring-up or aggregation behavior.
