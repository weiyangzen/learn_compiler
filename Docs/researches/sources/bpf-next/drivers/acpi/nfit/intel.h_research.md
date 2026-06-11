# Research: sources/bpf-next/drivers/acpi/nfit/intel.h

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/nfit/intel.h`
- Purpose: Intel NFIT command ABI header defining DSM payload structs, status codes, security bits, and firmware-activate constants shared by `core.c` and `intel.c`.
- Important symbols/config: packed payloads like `nd_intel_smart`, `nd_intel_get_security_state`, `nd_intel_fw_activate_dimminfo`, `nd_intel_bus_fw_activate_businfo`; constants such as `ND_INTEL_PASSPHRASE_SIZE`, `ND_INTEL_STATUS_*`, `ND_INTEL_SEC_STATE_*`, and firmware state/result enums.
- Dependencies/integration, risks, study notes: this is binary-layout-sensitive glue to firmware and libnvdimm op implementations, so packing, field widths, and status-value reuse matter; the overlapping `0x10007` constants for overwrite/query-progress are especially worth noting when following error mapping.
