# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/acpi.h

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/acpi.h`
Defines the ACPI-facing ABI constants for method names, package sizes per revision, SAR/geo/PPAG geometry, DSM revisioning, and helper prototypes, plus `!CONFIG_ACPI` stubs. It is the compile-time contract between BIOS table layout and the parsers in `acpi.c`, and the formulas for package sizes are especially important because parser selection is based on them. Study the stub behavior too: some helpers return `-ENOENT`, while others deliberately succeed with defaults (`get_pwr_limit`) or return sentinel success-like values (`get_wgds_table` returns `1`).
