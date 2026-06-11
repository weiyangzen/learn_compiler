# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-lakefield.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-lakefield.c`
Purpose: Lakefield PCH descriptor defining four communities with large static pin lists but no explicit mux/function tables.

Important symbols/configuration: `LKF_*` offsets; `lkf_pins[]` enumerates 267 pads grouped as EAST/NORTHWEST/WEST/SOUTHEAST; each community has explicit GPP ranges and GPIO bases. Integration role: ACPI HID `INT34C4`, routed through `intel_pinctrl_probe_by_hid`. Dependencies: common Intel core for GPIO/IRQ/pinctrl registration. Risks/study notes: many names encode subsystem wiring (`THC`, `ISH`, `AVS`, `MCSI`, `UFS`, panel control), making this mostly a topology description; absence of group/function tables means mux selection is not surfaced through this driver beyond raw GPIO/pad configuration.
