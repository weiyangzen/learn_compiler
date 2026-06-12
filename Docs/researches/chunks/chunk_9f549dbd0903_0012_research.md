# Chunk Research: chunk_9f549dbd0903_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 25983-28455

## Scope

This chunk is a middle slice of the generated MMHUB 9.4.1 register mask/shift header. It contains preprocessor constants only: no functions, structs, enums, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,107 `#define` entries: 1,051 `__SHIFT` constants and 1,056 `_MASK` constants. The imbalance is expected because the chunk starts inside the mask half of `VML2VC0_VM_INVALIDATE_ENG7_REQ` and ends inside the shift half of `DAGB5_WR_ADDR_DAGB_MAX_BURST1`.

## APIs And Data Defined

The exported API is the generated macro naming contract consumed by AMDGPU register helpers: `REGISTER__FIELD__SHIFT` gives a field low-bit position, and `REGISTER__FIELD_MASK` gives the packed mask. Consumers pair these names with register address macros from the companion `mmhub_9_4_1_offset.h` header and, where useful, reset/default values from `mmhub_9_4_1_default.h`.

Visible MMHUB virtual-memory and invalidation definitions include:

- Tail masks for `VML2VC0_VM_INVALIDATE_ENG7_REQ`, then complete request bitfields for invalidation engines 8-17. Each complete request block exposes `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, L2 PTE/PDE invalidate bits, L1 PTE invalidate, and protection-fault-status clear.
- Acknowledgement fields for invalidation engines 0-17, with `ACK` and `CLEAR_FAULT_STATUS_ADDR_ACK` shift/mask pairs.
- Address range low/high registers for invalidation engines 0-17. Low words expose `LOGICAL_ADDR_LO32` and `ENABLE` fields; high words expose `LOGICAL_ADDR_HI32`.
- VM context page-table base, start, and end address low/high fields for contexts 0-15.

Visible shared VM aperture, virtualization, and interconnect definitions include:

- `mmhub_utcl2_vmsharedpfdec` fields for PF-side MMIO base/limit, PCI control/arbitration, top-of-DRAM and DRAM2 limit registers, frame-buffer offset, system aperture default address LSB/MSB, steering, shared virtual reset request, memory-power light sleep, cacheable DRAM start/end/control, APT control, local HBM start/end/lock control, and XGMI local-frame-buffer control/size.
- Generic `MC_VM_XGMI_LFB_CNTL` and `MC_VM_XGMI_LFB_SIZE` aliases in the same PF area.
- `mmhub_utcl2_vmsharedvcdec` fields for frame-buffer base/top, AGP top/bottom/base, system aperture low/high, and `VMSHAREDVC0_MC_VM_MX_L1_TLB_CNTL` fields such as L1 enable, system access mode, advanced driver model, MTYPE, ATS, ATC, retry, and invalidation behavior.
- `mmhub_utcl2_vmsharedhvdec` fields for per-VF frame-buffer size/offset registers VF0-VF15, IOMMU controls, MARC base/reloc/length registers, PCIE ATS control for PF and VF0-VF15, UTCL2 clock-gating control, active function ID, and `VMSHAREDHV0_MC_VM_XGMI_GPUIOV_ENABLE` enable bits for VF0-VF15 plus PF.

Visible performance-counter definitions include:

- `ATCL2PFCNTR0_ATC_L2_PERFCOUNTER_LO/HI` result fields and `ATCL2PFCNTL0_ATC_L2_PERFCOUNTER0_CFG`, `...1_CFG`, and result-control fields for ATC L2 counters.
- `VML2PL0_MC_VM_L2_PERFCOUNTER0_CFG` through `...7_CFG` and `VML2PL0_MC_VM_L2_PERFCOUNTER_RSLT_CNTL` selector/control fields.
- `VML2PR0_MC_VM_L2_PERFCOUNTER_LO/HI` result fields.

Visible DAGB5 request/credit and bandwidth definitions include:

- `DAGB5_RDCLI0` through `DAGB5_RDCLI15` and `DAGB5_WRCLI0` through `DAGB5_WRCLI15`. Each client block defines virtual channel, TLB-credit check, urgent high/low thresholds, max/min bandwidth enable and value fields, OSD limiter enable, and max OSD.
- Read-side and write-side global controls: `DAGB5_RD_CNTL`, `DAGB5_WR_CNTL`, `DAGB5_RD_GMI_CNTL`, `DAGB5_WR_GMI_CNTL`, `DAGB5_RD_ADDR_DAGB`, and `DAGB5_WR_ADDR_DAGB`.
- Per-VC output max-burst and lazy-timer fields for DAGB5 read/write paths.
- Clock-gating and light-sleep override fields for DAGB5 read/write, L1TLB read/write, and ATCVM read/write clock-control registers.
- Read address-DAGB max-burst/lazy-timer client fields for clients 0-15, read VC0-VC7 controls, read miscellaneous control, read TLB credit, and read pending-summary registers for ASK, GO, global-send, TLB, OARB, and OSD.
- Write address-DAGB max-burst/lazy-timer client fields for clients 0-7 and the first two `DAGB5_WR_ADDR_DAGB_MAX_BURST1` shift entries for clients 8 and 9 before the chunk ends.

## Control Flow

There is no runtime control flow in this chunk. All definitions are compile-time constants.

The implied downstream flow is:

1. `amdgpu/mmhub_v9_4.c` includes `mmhub_9_4_1_offset.h`, `mmhub_9_4_1_sh_mask.h`, and `mmhub_9_4_1_default.h`.
2. MMHUB setup code uses SOC15 register access helpers and field helpers such as `REG_SET_FIELD`, `RREG32_SOC15_OFFSET`, and `WREG32_SOC15_OFFSET`.
3. Register address macros select the MMIO register, while these mask/shift macros pack or unpack field values.
4. Hardware-visible state changes only in the external C code that reads or writes MMIO registers; this header does not sequence those operations itself.

Within this slice, the conceptual programming flows supported by the macros are VM invalidation, VM context page-table programming, aperture setup, SR-IOV/PF/VF address-window programming, ATS/IOMMU control, MMHUB and ATC/VML2 performance-counter selection/readout, and DAGB5 arbitration/bandwidth/credit/clock-gating setup.

## State And Data Effects

The chunk has no mutable C state and performs no direct reads or writes. Its constants describe mutable hardware state in MMHUB 9.4.1:

- VM invalidation request and acknowledgement fields affect TLB/page-walk cache invalidation and protection-fault-status clearing for per-engine invalidation paths.
- VM context base/start/end address fields represent page-table roots and virtual address apertures for contexts 0-15.
- Shared PF/VC/HV aperture fields represent frame-buffer, AGP, system aperture, local HBM, DRAM, XGMI LFB, IOMMU, ATS, and SR-IOV VF mapping state.
- Perf-counter fields represent selection, mode, result control, and low/high counter data for ATC L2 and VM L2 monitoring.
- DAGB5 fields represent request routing, bandwidth throttling, urgent thresholds, outstanding request limits, virtual-channel behavior, TLB credit policy, pending status, and clock-gating or light-sleep overrides.

Incorrect constants here do not corrupt memory inside the header, but they can cause external driver code to set, clear, preserve, or decode the wrong hardware bits.

## Dependencies

- Direct C consumer found in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, which includes the MMHUB 9.4.1 offset, mask/shift, and default headers together.
- Companion address dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h` supplies the matching `mm...` register address constants and base-index information. This chunk does not define addresses.
- Companion reset/default dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h` supplies reset/default values for many visible registers, including invalidation request, shared VM, XGMI, and DAGB5 registers.
- Helper dependency: common AMDGPU/SOC15 register helpers expect exact generated names so token-pasting or field-helper calls can resolve `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Hardware-generation dependency: similar DAGB and MMHUB register families exist in other generated headers such as `mmhub_1_7_sh_mask.h`, but MMHUB 9.4.1 values are ASIC-specific and should not be treated as interchangeable.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently program an adjacent hardware field while compiling successfully.
- Macro spelling is part of the API. Renaming a register or field macro can break token-pasting consumers even if the numeric value is unchanged.
- Shift/mask pairs must remain aligned. The repeated VM context, invalidation engine, VF, perf-counter, DAGB client, VC, and client-burst/lazy-timer blocks are especially vulnerable to copy/paste drift across instance numbers.
- Full-width masks such as address payload fields and several low/high register halves require consumers to apply any required address shifting or range validation externally.
- Status and acknowledgement fields are sensitive: wrong masks for invalidate acknowledgements or pending summaries can make polling code miss completion, clear the wrong state, or misdiagnose a hang.
- SR-IOV and XGMI fields are security- and isolation-sensitive because PF/VF enable, aperture, ATS, IOMMU, and local-frame-buffer definitions affect what virtual functions can address.
- DAGB bandwidth, credit, and OSD fields affect arbitration and forward progress. Bad constants can produce performance regressions, starvation, over-throttling, or too many outstanding transactions.
- The file is generated-style hardware contract data. Manual edits risk divergence from the authoritative register database, the matching offset/default headers, and equivalent generated families in other ASIC versions.

## Unresolved Cross-Chunk References

- Lines before 25983 contain the `VML2VC0_VM_INVALIDATE_ENG7_REQ` heading, all shift entries, and the `PER_VMID_INVALIDATE_REQ_MASK`; this chunk starts with the remaining `ENG7_REQ` masks.
- Lines after 28455 complete `DAGB5_WR_ADDR_DAGB_MAX_BURST1` with client 10-15 shifts and all client 8-15 masks, then continue into later DAGB5 write-side definitions.
- The full file include guard, earlier MMHUB 9.4.1 register families, later register families, and closing `#endif` are outside this range.
- Absolute MMIO addresses and base-index values for the visible register names must be resolved from `mmhub_9_4_1_offset.h`.
- Legal enumerated values and programming order for flush types, MTYPE, ATS/IOMMU controls, perf-counter selectors, virtual channels, bandwidth windows, and clock-gating modes are not defined in this chunk.
- Runtime sequencing, locking, polling, and error handling for VM invalidation, aperture setup, performance counters, and DAGB configuration live in AMDGPU C sources rather than this generated header slice.
