# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-emmitsburg.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-emmitsburg.c`
Purpose: Emmitsburg PCH descriptor defining a large static pad map and community layout for the shared Intel core.

Important symbols/configuration: `EBG_*` offsets; `ebg_pins[]` covers 262 pads across server-oriented groups including eSPI, SATA, NCSI, GBE, JTAG, NAC signals; five community GPP arrays are wired into `ebg_communities[]`; no mux/function tables. Integration role: ACPI HID `INTC1071`, probed through `intel_pinctrl_probe_by_hid`. Dependencies: `pinctrl-intel.h` community macros and PM ops. Risks/study notes: community numbering is non-sequential in local variable names (`community3/4/5` after `community1`), but BAR numbering in `ebg_communities[]` is sequential and is what matters; review should focus on pad ranges and base indices.
