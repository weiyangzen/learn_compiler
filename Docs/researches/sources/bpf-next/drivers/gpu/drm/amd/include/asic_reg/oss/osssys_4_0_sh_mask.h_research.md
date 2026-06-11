# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_0_sh_mask.h

Source group: `group-001519-0aaff49c3137`
Grouped report: `Docs/researches/groups/group-001519-0aaff49c3137_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_0_sh_mask.h`

- Purpose: generated bitfield-definition header for the AMD OSSSYS block, mainly the Interrupt Handler (`IH_*`) and SEM subsystem (`SEM_*`). It provides `__SHIFT` and `*_MASK` macros for packing/unpacking MMIO register fields.
- Important symbols/configuration: `IH_VMID_*_LUT` and `IH_VMID_*_LUT_MM` define PASID lookup entries; `IH_COOKIE_[0-7]` describes interrupt metadata layout; `IH_RB_*`, `IH_RB_*_RING1`, `IH_RB_*_RING2` define ring-buffer control, base, read/write pointers, and doorbells; `IH_CNTL`, `IH_CNTL2`, `IH_STATUS`, `IH_PERFMON_CNTL`, `IH_LIMIT_INT_RATE_CNTL`, flood/storm/client-credit registers, virtualization registers (`IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `IH_CLIENT_CFG_*`, `IH_CID_REMAP_*`), and MMHUB/IOV violation logs. The SEM half mirrors this pattern with transport/cache/mailbox/perf/status/client-remap/atomic-response controls.
- Dependencies: this file is not self-sufficient; it depends on code that knows the register addresses and performs MMIO reads/writes. In practice it pairs with matching offset headers and register access helpers, but only the field layout is present here.
- Integration role: acts as ABI-like hardware documentation in C macro form. Driver code uses these masks to set precise bits without hardcoding constants, especially for interrupt ring setup, PASID/VMID translation, virtualization state, interrupt throttling, and SEM mailbox/translation behavior.
- Risks: there is no type safety or validation, so mixing the wrong register name, wrong IP version, or writing reserved bits is easy. This header is `osssys_4_0`, while the other prompt file is `osssys_4_2_0`; cross-version pairing is a concrete risk because newer offsets may not have matching 4.0 masks and field layouts may differ. Large repeated macro blocks also make copy/paste or generation errors hard to spot.
- Study notes: the file is easiest to read by subsystem: LUTs and cookies, IH ring engines, IH diagnostics/perf/flood handling, IH virtualization/client mapping, then SEM clock/cache/mailbox/response/remap/atomic controls. `*_SHIFT` plus `*_MASK` fully define field extraction rules; many address-like fields are aligned and therefore start at bit 2.
