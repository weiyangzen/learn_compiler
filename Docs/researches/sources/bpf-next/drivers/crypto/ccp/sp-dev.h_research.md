# Research: sources/bpf-next/drivers/crypto/ccp/sp-dev.h

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/sp-dev.h`
- Purpose: common device-model definitions for SP/CCP/PSP variants across PCI and platform buses.
- Important symbols: feature flags/macros (`PLATFORM_FEATURE_*`, `PSP_FEATURE()`), vdata structs (`ccp_vdata`, `sev_vdata`, `tee_vdata`, `platform_access_vdata`, `psp_vdata`, `sp_dev_vdata`), and `struct sp_device`.
- Dependencies/integration: consumed nearly everywhere in this subtree; it defines the register-offset/configuration tables that bus code binds to hardware IDs.
- Risks: the design relies heavily on function-pointer/vdata correctness; a wrong table entry routes the whole driver to wrong register offsets or unsupported feature flags.
- Study notes: read this header alongside `sp-pci.c` and `sp-platform.c` to understand how hardware generations are described.
