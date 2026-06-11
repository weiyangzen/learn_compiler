# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-alderlake.c

Source group: `group-002999-144a89c5fab2`
Grouped report: `Docs/researches/groups/group-002999-144a89c5fab2_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-alderlake.c`
- Purpose: Alder Lake family SoC data file for Intel PCH pinctrl/GPIO, covering at least Alder Lake-N and Alder Lake-S through shared generic Intel core code.
- Important symbols/config: register layout macros for N/S variants (`ADL_N_*`, `ADL_S_*`), giant `adln_pins[]`/`adls_pins[]` pin tables, `intel_padgroup` community groupings, `intel_community` arrays, and ACPI HID match table mapping HIDs to `adln_soc_data` or `adls_soc_data`.
- Dependencies/integration: depends entirely on `pinctrl-intel.h` macros such as `INTEL_GPP` and `INTEL_COMMUNITY_GPPS`; probe path is generic `intel_pinctrl_probe_by_hid`, PM uses `intel_pinctrl_pm_ops`.
- Risks: correctness is table-driven, so off-by-one pin ranges or wrong GPIO base values would break the generic core without local safeguards; some groups use `INTEL_GPIO_BASE_NOMAP`, indicating pads exposed to pinctrl but intentionally absent from gpio numbering.
- Study notes: this file is almost pure hardware description; the main thing to trace is how pin ranges are partitioned into communities/GPPs because that drives generic register addressing and GPIO numbering.
