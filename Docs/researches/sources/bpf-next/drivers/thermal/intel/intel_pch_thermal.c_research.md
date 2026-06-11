# Research: sources/bpf-next/drivers/thermal/intel/intel_pch_thermal.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/intel_pch_thermal.c`
PCI driver for Intel PCH thermal sensors: it maps MMIO, enables the sensor if BIOS did not, derives critical/hot/passive trips from hardware or ACPI, and registers a thermal zone per PCH family. Key symbols include the WPT register definitions, `GET_WPT_TEMP()/GET_PCH_TEMP()`, `pch_wpt_add_acpi_psv_trip()`, and the suspend/resume hooks; risks are long blocking behavior in `suspend_noirq()` while waiting for cooling and dependence on BIOS lock bits and hardware-programmed threshold registers.
