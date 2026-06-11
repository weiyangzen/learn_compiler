# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-cedarfork.c

Source group: `group-002999-144a89c5fab2`
Grouped report: `Docs/researches/groups/group-002999-144a89c5fab2_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-cedarfork.c`
- Purpose: Cedar Fork PCH description file with west/east community partitioning and no custom mux/group functions in the visible code.
- Important symbols/config: `CDF_*` register offset macros, exhaustive `cdf_pins[]` list, `cdf_community0_gpps[]` and `cdf_community1_gpps[]`, `cdf_soc_data`, ACPI match `"INTC3001"`.
- Dependencies/integration: generic Intel probe path `intel_pinctrl_probe_by_hid`; this file provides only topology/pin inventory, so any mux/GPIO behavior is inherited from the common Intel core.
- Risks/study notes: absence of explicit `groups`/`functions` means the visible role is likely GPIO/pad exposure rather than richer mux selection in this file; community ranges are dense and must stay consistent with hardware register blocks.
