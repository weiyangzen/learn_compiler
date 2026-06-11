# Research: sources/bpf-next/drivers/acpi/nfit/intel.c

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/nfit/intel.c`
- Purpose: Intel-family NFIT extension layer implementing DIMM security commands and bus/DIMM firmware activation operations on top of generic `ND_CMD_CALL`.
- Important symbols/config: sysfs attribute `firmware_activate_noidle`; exported capability/hooks `intel_fwa_supported()`, `intel_security_ops`, `intel_bus_fw_ops`, `intel_fw_ops`; helper paths build `nd_cmd_pkg` payloads for security state, passphrase changes, overwrite, DIMM arm/disarm, and bus activate.
- Dependencies/integration, risks, study notes: depends on `nfit_mem->dsm_mask`, `acpi_nfit_desc` state caching, and libnvdimm security/fw op contracts; risks are partial status-code translation, stale cached activate state unless `fwa_count` invalidation is followed correctly, and x86-gated security ops changing feature surface by build.
