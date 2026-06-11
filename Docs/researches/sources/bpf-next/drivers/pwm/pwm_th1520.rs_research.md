# Research: sources/bpf-next/drivers/pwm/pwm_th1520.rs

Source group: `group-003118-c44f191772e2`
Grouped report: `Docs/researches/groups/group-003118-c44f191772e2_research.md`

## `sources/bpf-next/drivers/pwm/pwm_th1520.rs`
- Purpose: Rust PWM driver for the T-HEAD TH1520 controller, using the Rust kernel PWM abstractions and a waveform-to-hardware translation model.
- Important symbols: `Th1520WfHw` as the hardware waveform representation, register helpers `th1520_pwm_ctrl/per/fp`, control bits `TH1520_PWM_START/CFG_UPDATE/CONTINUOUS_MODE/FPOUT`, and conversion helpers `ns_to_cycles()` / `cycles_to_ns()`.
- Dependencies/integration: platform/of driver for `thead,th1520-pwm`, allocates an `IoMem<0xB0>` region and clock resource, then registers a `pwm::Chip` with `TH1520_MAX_PWM_NUM = 6`; disable is represented by writing duty cycle zero instead of clearing start.
- Risks/study notes: inversion is inferred from waveform offset semantics rather than a direct polarity API; clock-rate exclusivity is explicitly missing in Rust today; probe rejects zero-rate and >1 GHz clocks, and write ordering matters because `START` must be written separately only on first enable.
