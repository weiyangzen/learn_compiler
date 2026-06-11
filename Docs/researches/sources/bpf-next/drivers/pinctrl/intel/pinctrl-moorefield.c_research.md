# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-moorefield.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-moorefield.c`
Purpose: Moorefield SoC descriptor using the Tangier-family pinctrl core, similar in style to Merrifield.

Important symbols/configuration: `mofld_pins[]` enumerate family-organized pads; `mofld_families[]` map 15 Tangier register families with `TNG_FAMILY`; no explicit mux groups/functions are declared in this file, unlike Merrifield. Integration role: ACPI HID `INTC1003`, probed by `devm_tng_pinctrl_probe`; imports `PINCTRL_TANGIER`. Dependencies: `pinctrl-tangier.h` and the Tangier core. Risks/study notes: duplicate logical names across the PTI block and GPIO North block indicate reused signal sets in different family contexts; review should focus on family boundaries and pin ordering since that is the ABI this file contributes.
