# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-denverton.c

Source group: `group-003000-5863a2db3901`
Grouped report: `Docs/researches/groups/group-003000-5863a2db3901_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-denverton.c`
Purpose: Denverton SoC descriptor driver that supplies static pin tables, mux groups, communities, and ACPI/platform IDs to the shared Intel pinctrl core.

Important symbols/configuration: `DNV_*` register offsets feed `INTEL_COMMUNITY_GPPS`; `dnv_pins[]` enumerates 154 pads; muxable groups/functions are only `uart0/1/2` and `emmc`; two communities split North and South with variable GPP definitions. Integration role: binds via ACPI HID `INTC3000` or platform ID `denverton-pinctrl`, then calls `intel_pinctrl_probe_by_hid`; uses explicit `subsys_initcall`/`module_exit` rather than `module_platform_driver`. Dependencies: `pinctrl-intel.h` macros and exported PM ops. Risks/study notes: correctness is almost entirely in pin numbering and group/mode tables; `uart0` and `uart2` reuse pins `60/61` with different per-pin modes, so any table mistake causes silent mux conflicts.
