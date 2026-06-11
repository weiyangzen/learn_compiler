# Research: sources/bpf-next/drivers/misc/ocxl/config.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/ocxl/config.c`
- Purpose: PCI/DVSEC configuration reader/writer for OCXL functions and AFUs.
- Important symbols: DVSEC discovery helpers, exported readers `ocxl_config_read_function()` / `ocxl_config_read_afu()`, setters for actag/PASID/TL/AFU state, PASID termination, reset-reload accessor helpers.
- Dependencies: PCI config-space APIs, POWER OCXL platform calls (`pnv_ocxl_*`), `misc/ocxl-config.h`, `ocxl_internal.h`.
- Integration role: decodes OCXL capability layout from PCI DVSEC, validates function/AFU metadata, configures transport-layer template/rate settings, and programs actag/PASID allocations assigned by higher layers.
- Key decoded fields: PASID capability, function max AFU index, AFU template version/name/MMIO/LPC memory, AFU control PASID/actag support, vendor-specific reset-reload state.
- Risks: several config reads poll on “data valid” or “termination in progress” bits with busy loops and timeouts; template parsing depends on version-specific length/layout; actag enable/base setters use narrow writes into config registers and assume masking is sufficient.
- Study notes: this file is the best source for OCXL PCI capability semantics in the subset; follow it before reading `core.c`.
