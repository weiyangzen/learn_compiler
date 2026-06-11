# Research: sources/bpf-next/include/soc/qcom/spm.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/qcom/spm.h`
- Purpose: minimal API for selecting Qualcomm SPM low-power modes.
- Important symbols: `enum pm_sleep_mode` and `spm_set_low_power_mode()`.
- Dependencies: none in this header.
- Integration role: platform power-management code uses this to push the desired standby/retention/power-collapse mode into an SPM driver instance.
- Risks: very thin contract; no return value or error reporting means callers must trust the driver state and input validity.
- Study notes: mode ordering is explicit via enum; actual register programming is elsewhere.
