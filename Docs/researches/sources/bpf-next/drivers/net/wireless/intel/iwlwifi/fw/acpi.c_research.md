# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/acpi.c

Source group: `group-002804-f5e77c68395f`
Grouped report: `Docs/researches/groups/group-002804-f5e77c68395f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/acpi.c`
Implements ACPI and DSM parsing for firmware runtime policy input: DSM caching, SAR (`WRDS`/`EWRD`), geo (`WGDS`), MCC (`WRDD`), TAS (`WTAS`), PPAG, PHY filters, GUID lock status, WBEM, DSBR, SPLC, and ECKV. The main helpers are `iwl_acpi_get_object()`, `iwl_acpi_get_dsm_integer()`, and WiFi-package selectors, which normalize BIOS packages into `iwl_fw_runtime` fields and validity bitmasks. This file is integration-heavy and revision-sensitive; risks are strict package-layout assumptions, silent truncation/padding for DSM buffers, and at least one suspicious type/value check in `iwl_acpi_get_pwr_limit()` that merits scrutiny.
