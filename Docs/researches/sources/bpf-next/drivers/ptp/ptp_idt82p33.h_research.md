# Research: sources/bpf-next/drivers/ptp/ptp_idt82p33.h

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ptp/ptp_idt82p33.h`
Purpose: constants and state layout for the 82P33xxx PTP driver.

Important symbols/configuration: firmware filename, channel/output limits, adjustment thresholds, phase resolution constants, default PLL/output masks, and structs `idt82p33_channel`, `idt82p33`, and `idt82p33_fwrc`.

Dependencies: includes PTP-related types, regmap, and hardware register definitions.

Integration role: supplies the driver’s private ABI: per-channel register addresses, EXTS bookkeeping, DDCO state, delayed work, and shared device-level masks/overhead data.

Risks: threshold and default-mask macros directly affect runtime adjustment strategy and channel exposure; `WRITE_PHASE_OFFSET_LIMIT` and `IDT_T0DPLL_PHASE_RESOL` encode hardware bounds that user-visible phase adjustment must respect.

Study notes: this header is the quickest way to decode channel fields like `dpll_tod_trigger`, `dpll_freq_cnfg`, and `discard_next_extts` when reading the implementation.
