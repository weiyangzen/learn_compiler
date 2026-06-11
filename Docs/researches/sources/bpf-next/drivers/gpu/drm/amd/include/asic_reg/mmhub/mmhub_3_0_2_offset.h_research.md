# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_offset.h

Source group: `group-001495-3046dc2c3059`
Grouped report: `Docs/researches/groups/group-001495-3046dc2c3059_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_offset.h`

This header is a pure register-offset map for AMD MMHUB 3.0.2 hardware. It defines preprocessor macros for register offsets and matching `*_BASE_IDX` values, grouped by MMHUB address blocks. There is no executable logic, type definition, or validation here; its value is as a canonical hardware/software contract layer for later register access code.

Important symbol groups visible in this file:
- `regDAGB0_*` and `regDAGB1_*`: dense register sets for two DAGB slices, covering read/write client entries (`RDCLI*`, `WRCLI*`), arbitration/credit controls, VC controls, performance counters, SDP controls, and fatal error status/clear registers.
- `regPCTL_*`: power/control block registers for MMHUB deep sleep, slice busy/allow state, register save ranges/exclusion sets, RENG RAM access, status, and perf counters.
- `regMMMC_VM_MX_L1_*`: L1 TLB status and perf counter registers.
- `regMMVM_L2_*`, `regMMUTC_*`, `regMMUTCL2_*`: MMU/UTCL2/L2 VM control space, including invalidate control, protection fault control/status, identity apertures, GCR/cache controls, translation assist, and credit-safety registers.
- `regMMVM_CONTEXT*_*`: per-context VM configuration for up to 16 contexts, including page-table base/start/end addresses and per-context PTE cache fragment sizing.
- `regMMVM_INVALIDATE_ENG*_*`: invalidate engine semaphore/request/ack/address-range programming for 18 engines.
- Shared VM aperture/location registers such as `regMMMC_VM_FB_LOCATION_*`, `regMMMC_VM_SYSTEM_APERTURE_*`, `regMMMC_VM_LOCAL_FB_ADDRESS_*`, and VF-specific FB size offsets.

Dependencies and integration role:
- The file depends only on the C preprocessor and its own include guard `_mmhub_3_0_2_OFFSET_HEADER`.
- It is meant to be included by lower-level AMDGPU/MMHUB code that combines these offsets with per-block base addresses noted in comments like `base address: 0x68000`.
- The paired `*_BASE_IDX` macros suggest integration with a register addressing abstraction that distinguishes register banks or base-index tables; in this file every visible base index is `0`, so variation likely comes from surrounding infrastructure rather than this header.
- The block comments (`addressBlock: ...`) are structurally important: they indicate which hardware functional area each macro family belongs to.

Risks and maintenance concerns:
- This file is highly brittle to ASIC revision mismatch: using `mmhub_3_0_2` offsets against a different IP revision would silently target the wrong registers.
- Because it is macro-only and untyped, there is no compile-time guard against mixing similarly named registers across blocks or slices.
- Large repetitive ranges (`CONTEXT0..15`, `INVALIDATE_ENG0..17`, `RDCLI0..23`, `WRCLI0..23`) increase the chance of copy/paste or generation errors; consumers should prefer iteration helpers elsewhere rather than hardcoding individual names.
- Reserved holes are visible (`RESERVE*`, missing offsets like the jump from `0x00a5` to `0x00a7`), so code must not assume contiguous usable register ranges.

Study notes:
- Treat this as an auto/generated ABI surface for register numbering, not as design documentation.
- For understanding behavior, the most informative clusters are the VM fault/invalidate registers, per-context page-table registers, and DAGB credit/VC control registers.
- The file exposes MMHUB’s major subdomains clearly: DAGB data path, power control, L1 TLB telemetry, UTCL2/L2 VM control, context programming, perf counters, and shared framebuffer/aperture configuration.
