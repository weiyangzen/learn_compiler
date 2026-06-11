# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-jasperlake.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-jasperlake.c`
Purpose: Jasper Lake PCH descriptor supplying a single SoC-wide pin/community topology to the common Intel core.

Important symbols/configuration: `JSL_*` offsets; `jsl_pins[]` spans 233 pads across four communities; several GPPs use special GPIO bases, notably `SPI` and `HVCMOS` as `NOMAP`, and `GPP_G` as `ZERO`. No pinmux function tables are defined. Integration role: ACPI HID `INT34C8`, probed via `intel_pinctrl_probe_by_hid`. Dependencies: shared Intel community/GPP machinery and PM ops. Risks/study notes: duplicated semantic names like `MODEM_CLKREQ` appear in different groups, so consumers must key off pin numbers, not labels; GPIO-base overrides mean logical GPIO numbering is non-linear.
