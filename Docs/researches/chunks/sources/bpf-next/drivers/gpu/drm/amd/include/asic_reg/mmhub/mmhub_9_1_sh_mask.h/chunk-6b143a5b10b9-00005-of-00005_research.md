## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`

Partial header chunk defining register bitfield `SHIFT` and `MASK` macros for AMD MMHUB 9.1 hardware blocks. This visible portion is purely preprocessor constants; it contains no functions, structs, runtime logic, or includes.

Purpose: provide symbolic bit positions and masks for MMHUB/UTCL2 memory-controller, VM aperture, TLB, clock-gating, reset, and ATC L2 performance-counter registers. Driver code can use these macros to compose or decode MMIO register values without hard-coded bit arithmetic.

Important visible register groups:

- `UTCL2_CGTT_CLK_CTRL`: clock-gating/test override masks such as `MGLS_OVERRIDE`, `SOFT_STALL_OVERRIDE`, and `SOFT_OVERRIDE`.
- `MC_VM_NB_*`: northbridge/MMIO and DRAM-top configuration, including MMIO base/limit, PCI MMIO enable, VGA hole, top-of-DRAM, TOM2, and framebuffer offset.
- `MC_VM_SYSTEM_APERTURE_*`: default physical page number LSB/MSB and logical low/high aperture address masks.
- `MC_VM_STEERING`: default steering field.
- `MC_SHARED_VIRT_RESET_REQ`: PF/VF reset request bitfields, relevant to virtualization/SR-IOV-style control.
- `MC_MEM_POWER_LS`: memory light-sleep setup/hold timing fields.
- `MC_VM_CACHEABLE_DRAM_ADDRESS_*` and `MC_VM_LOCAL_HBM_ADDRESS_*`: address-range masks for cacheable DRAM and local HBM, plus lock control.
- `MC_VM_FB_LOCATION_*` and `MC_VM_AGP_*`: framebuffer and AGP aperture base/top/bottom fields.
- `MC_VM_MX_L1_TLB_CNTL`: L1 TLB enable, system access mode, unmapped aperture behavior, advanced driver model, memory type, and ATC enable fields.
- `ATC_L2_PERFCOUNTER*`: low/high counter values, compare value, per-counter config, result selection, trigger, enable, clear, and saturate controls.

Dependencies and integration role: this header is meant to be consumed by AMD DRM kernel driver code alongside matching register-address headers. The macros encode ABI-relevant hardware register layout; correctness depends on pairing these masks with the right MMHUB 9.1 register offsets and using kernel MMIO read/write helpers elsewhere.

Risks: wrong mask/shift use can silently program hardware incorrectly, especially for address apertures, VM/TLB policy, PF/VF reset signaling, and performance-counter control. Several fields span high bits or full 32-bit registers, so callers must preserve unrelated bits when updating individual fields. Address fields are masked forms, not necessarily byte addresses; users must understand the register’s address granularity before shifting physical/logical addresses into these fields.

Study notes: this file is generated-style hardware definition data. Read it as a map from register names to bitfield layout. Useful patterns are `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; driver code likely combines them with helper macros to set/clear fields. The visible chunk ends with `#endif`, indicating this is the tail of the header.
