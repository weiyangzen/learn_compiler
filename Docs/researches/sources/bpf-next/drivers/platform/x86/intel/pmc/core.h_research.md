# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/core.h

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/core.h`
Purpose: Shared ABI/header for the PMC core driver family. It defines register offsets, device IDs, platform-independent data structures, and helper macros used by all PMC platform sources.

Important symbols/configuration:
- Register/bit constants for SPT, CNP, TGL, ADL, MTL, ARL, LNL, PTL, WCL.
- Core data structures: `pmc_bit_map`, `pmc_reg_map`, `pmc_info`, `pmc`, `pmc_dev`, `pmc_dev_info`.
- PMC indexing: `PMC_IDX_MAIN`, `PMC_IDX_IOE`, `PMC_IDX_PCH`.
- Helper macros: `pmc_for_each_mode` and `DEFINE_PMC_CORE_ATTR_WRITE`.

Dependencies:
- Pulls in ACPI/platform device headers and expects `struct telem_endpoint` from PMT support.
- Exposes externs for cross-file reuse of regmaps and bitmaps.

Integration role:
- Defines the contract between platform data files and `core.c`.
- `pmc_reg_map` is the key extension surface: if a field is populated, `core.c` may create corresponding debugfs/sysfs support.

Risks:
- `pmc_for_each_mode` is subtle and appears to suppress mode value `0`, which affects all LPM mode iteration users.
- `pmc_reg_map` has many optional fields; platform code can compile while leaving semantically required fields unset for some debugfs features.

Study notes:
- The header effectively documents the PMC driver architecture.
- New platform enablement is mostly “fill a `pmc_reg_map`, maybe add a `pmc_dev_info`, maybe add SSRAM `pmc_info` entries.”
