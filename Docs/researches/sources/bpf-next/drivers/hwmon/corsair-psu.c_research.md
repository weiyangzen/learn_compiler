# Research: sources/bpf-next/drivers/hwmon/corsair-psu.c

Source group: `group-001881-f6a301f7312c`
Grouped report: `Docs/researches/groups/group-001881-f6a301f7312c_research.md`

## `sources/bpf-next/drivers/hwmon/corsair-psu.c`
- Purpose: HID hwmon driver for Corsair digital PSUs, exposing input/output voltages, currents, powers, temperatures, fan speed/PWM mode, plus debugfs for uptime/vendor/product/OCP mode.
- Important symbols/config: PSU command protocol with length+opcode framing, `corsairpsu_linear11_to_int()` for PMBus-style LINEAR11 decoding, rail-selection indirection in `corsairpsu_request()`, cached support bitmasks for critical thresholds, and `corsairpsu_init()` for device initialization/re-init on resume.
- Integration/risk/study notes: depends on HID raw events, debugfs, and per-command support variability across PSU families; `late_initcall()` again avoids built-in ordering issues. Risks are protocol fragility from mixed raw access, device resets/shutdowns if misconfigured as noted in comments, and partial feature support requiring many `-EOPNOTSUPP`/visibility checks.
