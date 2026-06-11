# Research: sources/bpf-next/drivers/ptp/ptp_fc3.h

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ptp/ptp_fc3.h`
Purpose: state definitions for the FemtoClock3 driver.

Important symbols/configuration: `FW_FILENAME`, `MAX_FFO_PPB`, `TDC_GET_PERIOD`, and `struct idtfc3` fields for regmap access, hardware parameters, TDC polarity/frequencies, software timecounter, and write-overhead accounting.

Dependencies: includes PTP and regmap types; depends on an `idtfc3_hw_param` type defined elsewhere.

Integration role: captures all long-lived state consumed by `ptp_fc3.c`, especially the derived frequencies/counts used for conversions and worker scheduling.

Risks: many fields are derived at runtime from firmware/hardware and must stay internally consistent; bugs here manifest as silent time drift rather than obvious faults.

Study notes: `sub_sync_count`, `ns_per_sync`, `ns_per_counter`, and `tdc_offset_sign` are the key derived quantities to track through the C file.
