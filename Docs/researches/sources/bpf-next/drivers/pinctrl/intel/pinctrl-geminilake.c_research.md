# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-geminilake.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-geminilake.c`
Purpose: Gemini Lake SoC descriptor with multiple UID-scoped subcontrollers and explicit mux/function definitions.

Important symbols/configuration: `GLK_*` offsets use `INTEL_COMMUNITY_SIZE`, so the core synthesizes equal-sized pad groups; four `soc_data` blocks represent northwest/north/audio/scc UIDs `"1"`..`"4"`; mux groups/functions cover UART, PWM, I2C, SPI, SD/eMMC. Integration role: ACPI HID `INT3453` maps to a UID-indexed table handled by `intel_pinctrl_probe_by_uid`; manual `subsys_initcall` registration. Dependencies: shared Intel core for equal-size GPP construction. Risks/study notes: `glk_northwest_functions[]` uses names `"pmw0"`..`"pmw3"` while group names are `pwm*`; that looks like a likely typo in exported function names and is worth checking against bindings/users. Also `spi0b_grp` is grouped under `spi0` but not exposed as a separate function.
