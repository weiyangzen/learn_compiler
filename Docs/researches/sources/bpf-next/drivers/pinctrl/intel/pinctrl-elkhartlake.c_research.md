# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-elkhartlake.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-elkhartlake.c`
Purpose: Elkhart Lake PCH pinctrl descriptor split into multiple ACPI `_UID`-selected communities.

Important symbols/configuration: `EHL_*` offsets, `EHL_COMMUNITY`; six separate `ehl_community{0..5}_soc_data` blocks each with `.uid = "0"`..`"5"` and one community apiece; no mux groups/functions are defined here, only pad/community topology. Integration role: ACPI HID `INTC1020` maps to `ehl_soc_data_array`, and `intel_pinctrl_probe_by_uid` selects the correct per-UID dataset. Dependencies: shared Intel core plus ACPI UID matching. Risks/study notes: this file depends on firmware exposing the right `_UID`; because pins are numbered from zero inside each UID-specific block, readers need to treat each `soc_data` as a separate controller instance, not one global pin space.
