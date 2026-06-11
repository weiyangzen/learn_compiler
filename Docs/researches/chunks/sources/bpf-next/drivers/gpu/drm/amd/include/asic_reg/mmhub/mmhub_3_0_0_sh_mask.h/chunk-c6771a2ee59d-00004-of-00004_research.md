## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`

This chunk is the tail of an auto-generated-style AMD MMHUB register mask header for MMHUB 3.0.0. It defines bitfield `__SHIFT` and `__MASK` constants, grouped by `addressBlock` comments, and ends the header with `#endif`. The visible scope covers MMU TCL2 / VM shared / ATC L2 / L2 TLB control, status, translation-assist, and performance-counter registers.

Important symbols and configuration:
- VM aperture/location fields: `MMMC_VM_FB_LOCATION_*`, `MMMC_VM_AGP_*`, `MMMC_VM_SYSTEM_APERTURE_*` define framebuffer, AGP, and system aperture address field masks.
- L1 TLB control: `MMMC_VM_MX_L1_TLB_CNTL__*` exposes enable, system access mode, unmapped access handling, advanced driver model, ECO bits, and `MTYPE`.
- ATC L2 perf counters: `MM_ATC_L2_PERFCOUNTER{0,1}_CFG__*`, `MM_ATC_L2_PERFCOUNTER_{LO,HI}__*`, `MM_ATC_L2_PERFCOUNTER_RSLT_CNTL__*` define event selection, mode, enable/clear, and result routing.
- Translation/fault control: `MMUTCL2_TRANSLATION_BYPASS_BY_VMID__*`, `MMUTC_TRANSLATION_FAULT_CNTL{0,1}__*`, `MMUTCL2_FFBM_ENABLE_CNTL__*` control per-VMID bypass and default fault-page attributes.
- GPUVA VMID assist path: `MMUTC_GPUVA_VMID_TRANSLATION_ASSIST_{CNTL,REQUEST_*,RESPONSE_*}__*` defines request payload fields and response bits such as permissions, fragment size, snoop, TMZ, NACK/ACK, and no-allocate hints.
- L2 TLB status/perf: `MML2TLB_TLB0_STATUS__*`, `MML2TLB_TMZ_CNTL__*`, `MMUTCL2_L2TLB_CREDIT_SAFETY_FETCH_RDREQ__*`, and `MML2TLB_PERFCOUNTER{0..3}_CFG__*` plus result/lo/hi registers support TLB diagnostics and profiling.

Dependencies and integration role:
- The file is pure preprocessor data: no functions, structs, or executable logic.
- It is usable only alongside matching register-address definitions and whatever register read/modify/write helpers the driver uses; those are not visible here.
- The grouping strongly suggests direct consumption by AMDGPU MMHUB programming paths for VM setup, fault behavior, translation assist, and perf/debug instrumentation.

Risks:
- The header is repetitive and mask/shift driven, so copy/paste misuse is an obvious risk, especially between similarly named ATC and MML2TLB perf-counter blocks.
- Semantics are hardware-defined; setting bits like `ENABLE_ADVANCED_DRIVER_MODEL`, `TMZ_MODULATION`, fault default attributes, or `TRANSLATION_BYPASS_BY_VMID` incorrectly could alter memory translation/security behavior.
- The chunk starts with a bare `MC_VM_FB_NOALLOC_CNTL__ROUTER_GPA_MODE3_NOALLOC_MASK 0x00000010L` line without visible `#define`; in this partial view that is either truncated context or malformed text, so treat the boundary carefully.

Study notes:
- Read these macros as a register ABI layer: every `__SHIFT` gives bit position, every `__MASK` gives extraction/insertion mask.
- The `addressBlock` comments are the best map for understanding subsystem boundaries in this chunk.
- The most behaviorally meaningful areas here are VM aperture setup, fault default-page policy, VMID translation bypass, and translation-assist request/response encoding; the perf-counter blocks are mostly instrumentation scaffolding.
