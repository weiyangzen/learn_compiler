# Research: sources/bpf-next/include/uapi/linux/ndctl.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/ndctl.h`
- Purpose: UAPI for NVDIMM/ND control ioctls, including config-data access, vendor pass-through, address-range scrub, clear-error, and command packaging helpers.
- Important symbols/deps: Many packed command structs (`nd_cmd_*`), ioctl definitions on base `'N'`, device-type IDs, driver flags, family IDs, and helper inline functions `nvdimm_bus_cmd_name()` / `nvdimm_cmd_name()`.
- Integration/risk/study notes: Flexible-array payload wrappers and packed structs make this strongly ABI-sensitive; the inline name helpers are unusual in UAPI and useful for tooling but not authoritative for command validation; study bus-level vs DIMM-level command numbering carefully because some values overlap by namespace.
