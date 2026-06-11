# Research: sources/bpf-next/drivers/platform/x86/ibm_rtl.c

Source group: `group-003084-d40ce43392f5`
Grouped report: `Docs/researches/groups/group-003084-d40ce43392f5_research.md`

## `sources/bpf-next/drivers/platform/x86/ibm_rtl.c`
- Purpose: IBM Premium Real Time Mode driver that discovers an `_RTL_` table in the EBDA and toggles firmware real-time mode through I/O or MMIO command registers.
- Important symbols/config: module params `force` and `debug`; packed `struct ibm_rtl_table`; signature scan over EBDA; `ibm_rtl_write()` issues enter/exit commands and polls `command`/`command_status`; sysfs bus `ibm_rtl` with `version` and writable `state`.
- Dependencies/integration: requires legacy BIOS/EBDA access (`get_bios_ebda()`), optional DMI gating, `ioremap`/`ioport_map`, and a custom subsystem bus for sysfs exposure.
- Risks/study notes: explicitly disabled on EFI unless forced; relies on firmware-populated EBDA contents and platform-dependent command granularity/address type; driver exit forces mode back to non-PRTM to avoid leaving firmware in SMI-free mode.
