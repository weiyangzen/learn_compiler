# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-intel-platform.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-intel-platform.c`
Purpose: Generic Intel platform pinctrl driver that constructs `intel_pinctrl_soc_data` at probe time from firmware properties instead of hardcoded SoC tables.

Important symbols/configuration: `intel_platform_pinctrl_prepare_pins/group/community/soc_data()` read `intc-gpio-*` properties, allocate `pinctrl_pin_desc` and `intel_padgroup` arrays, normalize pin names by replacing `-` with `_`, and currently assume one community per device (`ncommunities = 1`). Integration role: ACPI HID `INTC105F` binds to `intel_platform_pinctrl_probe`, which then calls the common `intel_pinctrl_probe()`. Dependencies: device/fwnode property APIs and the shared Intel core. Risks/study notes: spec-version assumption is explicit and limiting; any future firmware exposing multiple communities via one node would not fit this code. Dynamic pin numbering is append-only by child-node order, so firmware child ordering is ABI-relevant.
