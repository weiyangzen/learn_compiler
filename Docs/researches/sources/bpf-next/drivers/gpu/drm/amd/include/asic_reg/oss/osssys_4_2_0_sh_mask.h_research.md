# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_2_0_sh_mask.h

Source group: `group-001520-2ee8645ea3a9`
Grouped report: `Docs/researches/groups/group-001520-2ee8645ea3a9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_2_0_sh_mask.h`

- Purpose: generated bitfield definition header for AMD OSSSYS 4.2.0 registers. It does not define register addresses; it defines `__SHIFT` and `__MASK` constants used to pack/unpack MMIO register fields.
- Important symbols/configuration: naming is uniformly `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Major groups visible here are:
  - `IH_*`: interrupt handler VMID/PASID LUTs, cookie payload layout, ring buffer control/base/rptr/wptr for multiple rings, status/perf counters, flood/storm/drop controls, client credit/error reporting, clock/power control, MMHUB, VF/PF virtualization, client remap/config, and last-interrupt info.
  - `SEM_*`: semaphore/UTC/UTCL2/MCIF/mailbox/atomic/EDC/clock/power/status controls, including per-client response addresses and VF-related controls.
- Dependencies: intended to be consumed by low-level register programming code together with matching offset/address headers and generic bitfield composition logic. Typical usage pattern is `(value << ...__SHIFT) & ..._MASK` and masking extracted register reads.
- Integration role: this is ABI-like hardware contract data for the AMD DRM driver. These constants encode how software talks to the OSSSYS IP block, especially interrupt rings, PASID/VMID association, SR-IOV/VF handling, MMHUB/SEM integration, and diagnostic/error reporting.
- Risks:
  - Version sensitivity is high: these masks are for `4_2_0`; mixing them with offsets or code for another IP revision can silently program wrong bits.
  - The file is pure macros with no type safety, so wrong-field/wrong-register combinations will still compile.
  - Many registers expose `RESERVED` fields; writing nonzero reserved bits is an obvious hardware-compatibility hazard.
  - Repeated near-identical ring definitions (`RING1`, `RING2`, base ring) and paired LUTs (`IH_VMID_*`, `IH_VMID_*_MM`) make copy/paste mistakes likely.
  - Some state spans multiple registers (`IH_COOKIE_1/2` timestamp, `IH_COOKIE_4..7` context ID chunks), so readers need to reconstruct multiword values correctly.
- Study notes:
  - Start with `IH_RB_CNTL`, `IH_RB_BASE*`, `IH_RB_RPTR`, `IH_RB_WPTR*`, and `IH_STATUS`; they define the core interrupt ring programming model.
  - `IH_COOKIE_*` shows the interrupt record metadata layout: client/source/ring/vmid, timestamp, PASID, and context ID fragments.
  - SR-IOV / VF support is prominent: `IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `IH_VF_RB*`, `IH_GPU_IOV_VIOLATION_LOG`, `SEM_GPU_IOV_VIOLATION_LOG`.
  - `SEM_*` is a second sub-block in the same header, covering coherency/mailbox/translation/power features rather than the main IH ring path.
