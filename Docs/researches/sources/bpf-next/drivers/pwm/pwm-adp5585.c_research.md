# Research: sources/bpf-next/drivers/pwm/pwm-adp5585.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-adp5585.c`
- Purpose: PWM driver for ADP5585/ADP5589 MFD chips, configuring a single PWM output on the R3 pin.
- Important symbols: `pwm_adp5585_request()`/`free()` mux the pin between PWM and GPIO; `pwm_adp5585_apply()` programs 16-bit on/off counts at a fixed 1 MHz oscillator; chip variant data lives in `struct adp5585_pwm_chip` and the platform ID table.
- Dependencies/integration: depends on parent `adp5585_dev` regmap/register-layout data, uses `device_set_of_node_from_dev()` to inherit firmware node from the parent, and hooks into the core through `.request`, `.free`, `.apply`, `.get_state`.
- Risks: only normal polarity; disabling clears `ADP5585_PWM_EN` and drives low immediately; period is clamped to `ADP5585_PWM_MAX_PERIOD_NS`, so state can differ from request; comments note atomic execution but unverified wait-for-period semantics.
- Study notes: variant support is purely register-address selection via `driver_data`.
