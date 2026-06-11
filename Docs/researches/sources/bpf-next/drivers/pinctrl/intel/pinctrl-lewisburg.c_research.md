# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-lewisburg.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-lewisburg.c`
Purpose: Lewisburg PCH descriptor using fixed-size community layout rather than explicit per-GPP community tables.

Important symbols/configuration: `LBG_*` offsets; `LBG_COMMUNITY` expands to `INTEL_COMMUNITY_SIZE(..., 24, 3, ...)`, so the core builds 24-pad groups with three PAD_OWN registers each; `lbg_pins[]` covers 247 pads across five communities. Integration role: ACPI HID `INT3536`, probed by `intel_pinctrl_probe_by_hid`. Dependencies: the common core’s equal-size padgroup synthesis. Risks/study notes: no functions/groups are declared, so this is pure pad/GPIO description. Community BAR numbers skip `2`, which is deliberate in the static list and worth preserving because BAR index, not array position, drives resource mapping.
