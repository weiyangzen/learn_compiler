# Research: sources/bpf-next/drivers/ptp/ptp_clockmatrix.h

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ptp/ptp_clockmatrix.h`
Purpose: shared constants and state structures for the ClockMatrix driver.

Important symbols/configuration: firmware filename and limits (`MAX_TOD`, `MAX_PLL`, `MAX_REF_CLK`), default ToD/PLL/output-mask addresses, phase-pull-in thresholds, `enum fw_version`, `enum ptp_pll_mode`, and the layouts of `struct idtcm_channel`, `struct idtcm`, and firmware record `struct idtcm_fwrc`.

Dependencies: includes PTP, regmap, ktime, and hardware register headers.

Integration role: defines the persistent driver model used by `ptp_clockmatrix.c`, especially per-channel register block addresses, operating mode callbacks, EXTS bookkeeping, and firmware metadata.

Risks: many magic defaults live here, so misreading these macros can mislead debugging; `struct idtcm_channel` mixes public PTP callbacks with private hardware register offsets and mode callbacks, making it the central mutable state object.

Study notes: read this header before the C file to decode channel fields like `tod_read_primary`, `hw_dpll_n`, `sync_src`, and `output_mask`.
