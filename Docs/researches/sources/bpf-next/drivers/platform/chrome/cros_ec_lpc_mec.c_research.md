# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_lpc_mec.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_lpc_mec.c`
Microchip MEC EMI access helper for the LPC transport. It owns the MEC port window globals, optional ACPI mutex acquisition, access-mode setup, and the byte/auto-increment read-write loop used by the parent LPC driver. Important symbols are `cros_ec_lpc_mec_lock()`, `cros_ec_lpc_mec_in_range()`, `cros_ec_lpc_io_bytes_mec()`, and `cros_ec_lpc_mec_acpi_mutex()`. Integration role: transport-specific backend for `cros_ec_lpc.c`. Risks/study notes: state is global (`mec_emi_base`, `mec_emi_end`, `aml_mutex`), so the helper assumes one active MEC address space and one ACPI mutex selection for the whole module.
