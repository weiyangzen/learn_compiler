# Research: sources/bpf-next/include/linux/pwm.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/pwm.h`
Purpose: full PWM core consumer/provider API, state model, waveform model, chip/device abstractions, lookup tables, and config-dependent stubs. Important pieces are `struct pwm_state`, `struct pwm_waveform`, `struct pwm_ops`, `struct pwm_chip`, `struct pwm_device`, consumer helpers (`pwm_apply_*`, `pwm_config`, `pwm_enable/disable`), provider registration helpers, and lookup-table support. Integration is broad across OF/fwnode, GPIO, char-dev exposure, and driver callbacks; risks are state-vs-hardware distinctions, atomic vs sleepable application paths, config-disabled fallback behavior, and waveform support only when the chip advertises matching callbacks.
