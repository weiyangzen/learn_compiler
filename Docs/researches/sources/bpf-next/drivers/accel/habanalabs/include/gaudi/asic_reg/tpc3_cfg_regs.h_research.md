# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc3_cfg_regs.h

Source group: `group-000998-c9d6daccd300`
Grouped report: `Docs/researches/groups/group-000998-c9d6daccd300_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc3_cfg_regs.h`
- Purpose: auto-generated address map for `TPC3_CFG`, the configuration/register interface for TPC instance 3.
- Important symbols/configuration: same major areas as the earlier CFG headers: kernel tensor descriptors, queue-manager tensor descriptors, kernel/TID launch parameters, `SRF_[0..31]`, execution and stall commands, rate limits, interrupt registers, LUT bases, debug memory, counters, and MBIST controls.
- Dependencies: standalone macro header, dependent on external code for actual register access and bit interpretation.
- Integration role: enables driver code to configure tensor layouts and execution state for TPC3 without changing higher-level logic; only the MMIO base offsets differ from TPC1/TPC2.
- Risks: the file’s value is entirely in address correctness, so any accidental regeneration mismatch would silently break hardware access; duplicated naming quirks such as `ICACHE_BASE_ADDERESS_LOW/HIGH` remain part of the callable interface.
- Study notes: the repeated 16 tensor banks, 5 dimensions, and 32 SRF registers suggest the hardware interface contract is strongly regular across TPC instances. `0xEC6400` continues the visible per-instance address stepping.
