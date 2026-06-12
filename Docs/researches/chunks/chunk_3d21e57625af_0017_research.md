# Chunk Research: chunk_3d21e57625af_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 39674-42355

## Scope

This chunk is a generated AMD GC 10.1.0 register bitfield mask header section. It contains C preprocessor constants for register field shifts and masks, using the local pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

There are no functions, types, executable statements, or in-file control branches. The API exposed by this chunk is a set of numeric bitfield definitions consumed by AMDGPU register access code when packing, unpacking, or preserving fields in GC, GRBM, RLC, SDMA, GCVM, CAC, and SPM MMIO registers.

## API Surface

The chunk begins with GRBM and CAM field definitions:

- `GRBM_GFX_CNTL_SR_SELECT` and `GRBM_GFX_CNTL_SR_DATA` expose small selector fields for indexed graphics-control state, including pipe, ME, VMID, and queue identifiers.
- `GRBM_CAM_INDEX`, `GRBM_HYP_CAM_INDEX`, `GRBM_CAM_DATA`, `GRBM_HYP_CAM_DATA`, and their `_UPPER` variants define CAM address and remap-address fields. The lower data registers split address/remap address into 16-bit halves, while upper registers expose only the upper two address bits.
- `GC_IH_COOKIE_0_PTR` defines a 20-bit interrupt-handler cookie pointer field.

The RLC GPU IOV and hypervisor-facing register group covers a large virtualization surface:

- VF enable/count fields, context size/location/offset fields, VM busy status registers, active function IDs, scheduler block metadata, scheduler data, and active-function bitmaps.
- Command/status registers such as `RLC_GPU_IOV_CFG_REG1` and `_REG2`, including command type, execute strobe, interrupt enable, current function ID, next function ID, and command status.
- RLCV and PACE timer controls/status, including timer enable, auto-rearm, interrupt clear, status, and synchronized enable/auto-rearm status bits.
- Doorbell status/set/clear masks for 31 VFs plus a PF bit, VF masks, virtualization reset requests, interrupt status/disable/force registers, and PACE interrupt force.
- Hypervisor semaphores 0-3 using 5-bit `CLIENT_ID` fields, RLC clock/busy controls, reset-vector exit bits, bootload size/address fields, IH cookie data/control, and RLC/SMU response registers.
- RLC microcode/checksum and memory access windows for GPM, PACE, GPU IOV, RLCV, RLCP, SRM DRAM/ARAM, scratch, and GTS offset registers.
- SDMA virtualization state from the RLC side, including SDMA0/SDMA1 preempted/saved/restored flags and SDMA busy status bitmaps.

Two SDMA hypervisor decoder address blocks are defined symmetrically:

- `gc_sdma0_sdma0hypdec` provides `SDMA0_UCODE_ADDR/DATA`, VM context address low/high fields, active function ID fields, VM context control, virtual reset request, VF enable, context register type bitmaps, and `SDMA0_VM_CNTL`.
- `gc_sdma1_sdma1hypdec` mirrors the same API as `SDMA1_*`.
- The context-register type bitmaps enumerate which SDMA graphics-ring and mid-command context registers belong to context save/restore categories, including RB controls/base/RPTR/WPTR, IB controls/base/size, context status/control, doorbell/doorbell offset, CSA address, preempt, poll address, AQL control, minor pointer update, and mid-command data fields.

The `gc_gcvmsharedhvdec` block defines shared virtualization memory-management fields:

- `GCMC_VM_FB_SIZE_OFFSET_VF0` through `_VF31` expose per-VF 16-bit framebuffer size and 16-bit framebuffer offset fields.
- IOMMU/MARC controls define global MARC enable, four MARC base low/high pairs, four MARC relocation low/high pairs, four MARC length low/high pairs, and per-MARC enable/readonly bits on relocation-low registers.
- `GCVM_IOMMU_CONTROL_REGISTER`, `GCVM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`, and `GCVM_PCIE_ATS_CNTL` provide IOMMU enable, performance optimization enable, STU, and ATC enable fields.
- `GCVM_PCIE_ATS_CNTL_VF_0` through `_VF_31` provide one ATC-enable bit per VF register.
- `GCUTCL2_CGTT_CLK_CTRL` defines clock-gating timing and override fields, and `GCMC_SHARED_ACTIVE_FCN_ID` exposes shared active VF ID/PF-VF selection bits.

The `gccacind` block covers graphics CAC and power/throttling instrumentation:

- PCC and PWRBRK stall-pattern controls define step intervals, begin/end steps, throttle pattern bit counts, instant throttle increment/decrement bits, and dither mode where present.
- Packed stall-pattern registers store 15-bit PCC/PWRBRK patterns in pairs, with final single-pattern registers for pattern 7.
- `GC_CAC_ID`, `GC_CAC_CNTL`, `GC_CAC_OVR_SEL`, and `GC_CAC_OVR_VAL` define CAC block/signal selection, force-disable, threshold, override selection, and override value fields.
- Many `GC_CAC_WEIGHT_*` registers define 16-bit per-signal weights for blocks such as BCI, CB/CBR, CP, DB/DBR, GDS, LDS, PA, PC, SC, SPI, SQ, SX/SXRB, TA, TCP, TD, RMI, EA, UTCL2 ATCL2/router/VML2/walker, CU, UTCL1, GE, PMM, GL2C, GUS, and PH.
- `GC_CAC_ACC_*` registers expose accumulated CAC counters for the same functional blocks. SQ counters are split into lower/upper register pairs, implying wider accumulator values than the single-register counters.
- `GC_CAC_OVRD_*` registers provide per-block override masks and values for many graphics blocks.
- Release/stall/PWRBRK LUT registers encode transition tables in packed 3-bit or 5-bit `FIRST_PATTERN_*` fields, split across ranges 1-8, 9-16, and 17-20 where needed.
- Fixed-pattern performance counters 1-10 expose 17-bit counter fields, and `HW_LUT_UPDATE_STATUS` reports done/error/error-step state for update tables 1-5.

The later indirect CAC and SPM blocks define:

- `secacind`: `SE_CAC_ID`, `SE_CAC_CNTL`, `SE_CAC_OVR_SEL`, and `SE_CAC_OVR_VAL`, matching the global CAC selector/control/override shape for shader engine scope.
- `spmglbind`: global sample-delay registers for CPG, CPC, CPF, GDS, GCR, PH, GE, GUS, CHA/CHCG, ATCL2, VML2, SDMA0/1, GL2A0-3, GL2C0-15, EA0-15, and CHC0-3. Each uses a 6-bit `SAMPLEDELAY` field plus reserved upper bits.
- `spmind`: shader-engine and shader-array sample-delay registers for SPI, SQG, CBR, DBR, SA0 SX/PA/GL1/CB/DB/SC/RMI/GL1C blocks, and WGP00-WGP02 TA/TD/TCP instances. These also follow the 6-bit `SAMPLEDELAY` plus reserved upper-bit pattern.

The chunk ends at the first shift definition for `SE_SA0WGP02TCP1_SAMPLEDELAY`; that register's remaining reserved shift and mask definitions are outside the requested line range.

## Control Flow

No runtime control flow exists in this chunk. Hardware control flow is implied by field naming and by downstream MMIO users:

- RLC GPU IOV command registers imply a command lifecycle: select command type and function IDs, assert `CMD_EXECUTE`, optionally enable execute interrupt, then observe `CMD_STATUS` and interrupt/status registers.
- Timer registers imply enable, auto-rearm, interrupt-clear, and synchronized status paths for RLCV and PACE timers.
- Doorbell and interrupt registers provide status/set/clear/disable/force style flows, but write semantics are not encoded by the macros.
- VF reset and SDMA context flags imply virtualization save/restore/preempt/FLR state transitions that are driven by firmware or hypervisor-facing driver code.
- MARC/IOMMU/ATS registers imply address-translation setup ordering: program base/relocation/length fields, enable per-region bits and readonly attributes, then enable IOMMU/ATS features as appropriate.
- CAC and stall-pattern LUT fields imply a programming flow for selecting counters/signals, configuring weights or overrides, programming transition LUTs, and reading update status/performance counters.
- SPM sample-delay registers are passive timing configuration fields; the chunk exposes no sequencing around when sampling must be stopped or restarted.

## State And Data Model

The modeled state is hardware register state, not C heap or stack state. Important state groups include:

- Graphics register-broadcast targeting state via GRBM selector/data fields.
- CAM remapping state for normal and hypervisor CAM address/remap registers.
- RLC virtualization state: enabled VFs, active functions, scheduler state, VM busy bitmaps, doorbells, interrupts, reset requests, function transitions, semaphore owners, firmware response/status, and hypervisor reset/boot state.
- RLC and SDMA firmware/memory-window state: microcode addresses/data, IRAM/ARAM/DRAM/scratch windows, checksum registers, bootload address/size, and GTS offsets.
- SDMA0/SDMA1 per-engine virtualization state: active VF/PF identity, VM context base/control, VF enable, virtual reset request, context-save register membership, and VM control commands.
- Shared GCVM state: per-VF framebuffer aperture size/offset, MARC base/relocation/length windows, IOMMU/ATS enablement, clock-gating overrides, and shared active function identity.
- CAC/throttling state: signal selectors, thresholds, weights, accumulators, per-block overrides, stall/release/PWRBRK pattern transition LUTs, fixed-pattern counters, and LUT update status.
- SPM state: 6-bit sample-delay values across global, shader-engine, shader-array, and WGP-local performance-monitoring signal sources.

Most masks are 32-bit constants suffixed with `L`. Common layouts include 1-bit flags, 5-bit VF/function IDs, 6-bit sample delays, packed 16-bit size/offset or weight halves, packed 3-bit/5-bit LUT entries, and full 32-bit data/status/counter fields.

## Dependencies

This header chunk depends on the surrounding generated AMDGPU register ecosystem:

- Register address offsets are not defined in this chunk; callers need the matching GC 10.1.0 offset/address headers for MMIO register addresses.
- AMDGPU register helper macros/functions are expected to combine these `*_SHIFT` and `*_MASK` constants with raw register values.
- Correct use depends on GC 10.1.0 hardware documentation for reset values, write-one-to-clear behavior, self-clearing/strobe semantics, field units, and reserved-bit requirements.
- RLC/SDMA virtualization fields depend on firmware and hypervisor protocols that are not present in this generated mask header.
- CAC and SPM fields depend on performance/power management code that knows which indirect index windows, selectors, sampling modes, and update status bits correspond to these masks.
- Adjacent chunks are required for complete logical register groups at both boundaries.

## Risks

- Reserved fields are explicitly represented in many masks. Writers must preserve reserved bits unless the hardware guide says otherwise.
- Several command, interrupt, doorbell, reset, and status registers have set/clear/force naming, but this header does not encode whether fields are write-one-to-clear, write-one-to-set, level, pulse, sticky, or read-only.
- RLC GPU IOV command and function-ID fields can affect PF/VF scheduling and context ownership. Incorrect packing could target the wrong VF, transition the wrong function, or leave command execution ambiguous.
- Doorbell and interrupt masks use bitmaps where bit 31 often represents PF and lower bits represent VFs. Off-by-one errors can cross PF/VF isolation boundaries.
- SDMA context-reg type bitmaps classify context-save/restore register sets. Missing or extra bits can corrupt SDMA queue state across preemption or virtualization transitions.
- MARC and framebuffer aperture fields are split across low/high and size/offset registers. Partial updates or wrong alignment assumptions can create incorrect address translations or memory isolation failures.
- CAC weight/accumulator/override fields are dense and repetitive. Copy-paste mistakes between similarly named blocks can silently skew power accounting or throttling behavior.
- SPM sample-delay definitions are highly repetitive and share one layout; a caller still needs correct register addressing and block instance selection to avoid programming the wrong signal source.

## Unresolved Cross-Chunk References

- The source before line 39674 likely contains prior GC/GRBM register definitions and the file prologue/include guard; this chunk begins directly at `GRBM_GFX_CNTL_SR_SELECT`.
- `RLC_GPU_IOV_CFG_REG6` and `_REG8` are present here, while other numbered RLC GPU IOV config registers may be in adjacent chunks. The full configuration register sequence is not visible in this range.
- The chunk starts after some GRBM/GPU virtualization context and may depend on preceding address-block comments or register groups not included here.
- The SDMA0/SDMA1 hypervisor decoder blocks appear complete in this range, but their address offsets and any non-hypervisor SDMA register definitions are outside this chunk.
- CAC weight, accumulator, override, and LUT definitions may continue logically from generated metadata not present here; only masks/shifts within this line range were reviewed.
- `spmind` sample-delay definitions continue past line 42355. `SE_SA0WGP02TCP1_SAMPLEDELAY` is incomplete in this chunk because only its `SAMPLEDELAY__SHIFT` line is visible; the reserved shift and masks are expected in the next chunk.
