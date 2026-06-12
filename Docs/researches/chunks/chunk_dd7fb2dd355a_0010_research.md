# Chunk Research: chunk_dd7fb2dd355a_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 21071-22628

## Scope

This chunk is the tail of the generated MMHUB 1.8.0 shift/mask header. It exports C preprocessor constants for MMHUB register fields: every register field generally has a `__SHIFT` constant and a matching `__MASK` constant. There are no functions, structs, runtime branches, or executable statements in the chunk; the API is compile-time register metadata consumed by AMDGPU register accessor helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_OFFSET`.

## API Surface

The chunk begins in the middle of the VM invalidate request table. It completes `VM_INVALIDATE_ENG5_REQ` and defines complete request field layouts for engines 6 through 17. Each request register uses a 16-bit `PER_VMID_INVALIDATE_REQ` field plus control bits for `FLUSH_TYPE`, invalidating L2 PTEs and PDE0/PDE1/PDE2, invalidating L1 PTEs, clearing protection-fault status address, and `LOG_REQUEST`.

It then defines per-engine invalidation acknowledgment and address-range fields for engines 0 through 17:

- `VM_INVALIDATE_ENG*_ACK` has `PER_VMID_INVALIDATE_ACK`.
- `VM_INVALIDATE_ENG*_ADDR_RANGE_LO32` has `ADDR_RANGE_LO32` plus `INVALIDATE_ADDR_RANGE`.
- `VM_INVALIDATE_ENG*_ADDR_RANGE_HI32` has `ADDR_RANGE_HI32`.

The chunk defines VM context page-table address fields for contexts 0 through 15:

- `VM_CONTEXT*_PAGE_TABLE_BASE_ADDR_LO32` and `_HI32` expose `PAGE_DIRECTORY_ENTRY_LO32` / `PAGE_DIRECTORY_ENTRY_HI32`.
- `VM_CONTEXT*_PAGE_TABLE_START_ADDR_LO32` and `_HI32` expose logical start-page fields.
- `VM_CONTEXT*_PAGE_TABLE_END_ADDR_LO32` and `_HI32` expose logical end-page fields.

The `aid_mmhub_utcl2_vmsharedpfdec` block exposes shared physical-function VM aperture and routing controls, including northbridge MMIO base/limit, PCI MMIO enable, VGA hole, top-of-DRAM fields, FB offset, default system aperture physical page number, steering, shared virtualization reset, memory light-sleep timing, cacheable DRAM aperture start/end/control, local HBM aperture start/end/lock, UTCL2 clock-gating timing/overrides, XGMI LFB region/size, and host mapping mode.

The `aid_mmhub_utcl2_vmsharedvcdec` block defines virtual-client aperture fields: FB location base/top, AGP top/bottom/base, system aperture low/high logical addresses, and `MC_VM_MX_L1_TLB_CNTL` fields used to enable the L1 TLB, set system access mode, control unmapped aperture behavior, enable advanced driver model behavior, set ECO bits, memory type, and ATC.

The `aid_mmhub_utcl2_vmsharedhvdec` block defines hypervisor/SR-IOV-oriented VM controls:

- `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`, each carrying VF FB size and offset halves.
- `VM_IOMMU_MMIO_CNTRL_1`, `VM_IOMMU_CONTROL_REGISTER`, and `VM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`.
- Four MARC base, relocation, and length register pairs, where low halves are page-aligned from bit 12 and relocation low halves also carry enable/read-only bits.
- `VM_PCIE_ATS_CNTL` plus `VM_PCIE_ATS_CNTL_VF_0` through `VF_15`, mainly exposing ATC enable and, for PF, STU.
- `MC_SHARED_ACTIVE_FCN_ID` and `MC_VM_XGMI_GPUIOV_ENABLE`, exposing VF/PF function identity and per-VF/PF XGMI GPUIOV enable bits.

The performance-counter blocks define repeated low/high result and configuration formats:

- `ATC_L2_PERFCOUNTER_*`: two ATC L2 configurable counters, result low/high fields, result select, start/stop triggers, enable-any, clear-all, and stop-on-saturate.
- `MC_VM_L2_PERFCOUNTER*`: eight VM L2 configurable counters with the same `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR` shape, plus result-control and result low/high registers.
- `L2TLB_PERFCOUNTER*`: four L2TLB configurable counters with the same counter-control pattern and result registers.

The `aid_mmhub_utcl2_l2tlbdec` block also defines `L2TLB_TLB0_STATUS` and UTC GPUVA/VMID translation-assist request/response registers. The request carries address, VMID, VFID/VF, GPA mode, requested permissions, client ID, and request bit. The response carries address, permissions, fragment size, snoop/SPA/IO/PTE TMZ/NO_PTE, memory type, MEMLOG, LLC allocation hint, NACK, and ACK.

The final `aid_mmhub_mm_cane_mmcanedec` block defines MM_CANE clock-gating override and error-status fields, including SDPM/SDPS response status bits, clear/busy/fatal/interrupt flags, and corrected/uncorrected error status low/high fields with validity, address, memory ID, ECC/parity, error info, counters, and poison/FED markers.

## Control Flow

There is no local control flow. Runtime control flow enters through C files that include this header and use the macros as field descriptors. In `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`, observed users include:

- `mmhub_v1_8_get_fb_location`, which reads `regMC_VM_FB_LOCATION_BASE` and `regMC_VM_FB_LOCATION_TOP`, masks with `MC_VM_FB_LOCATION_BASE__FB_BASE_MASK` and `MC_VM_FB_LOCATION_TOP__FB_TOP_MASK`, and shifts the page fields into byte addresses.
- `mmhub_v1_8_setup_vm_pt_regs`, which writes VM context page-table base low/high registers using context address spacing derived from adjacent register offsets.
- GART/system aperture setup code that writes AGP, FB, system aperture, default aperture, and `MC_VM_MX_L1_TLB_CNTL` fields.
- `mmhub_v1_8_program_invalidation`, which programs all 18 invalidation address ranges using engine address-range register spacing.
- `mmhub_v1_8_init`, which records the base invalidation request/ack registers and computes context, engine, and address-range distances from register offsets.
- MMHUB RAS tables that include `regMM_CANE_CE_ERR_STATUS_LO/HI` and `regMM_CANE_UE_ERR_STATUS_LO/HI`.

Display code also references several same-named MMHUB register fields through generated display register tables, especially context0 page-table base/start/end and system aperture/default address registers.

## State Model

The state described by these macros is hardware state in MMHUB registers. Important state groups visible in this chunk are:

- VM invalidation state: per-engine request bits, acknowledgment bits, and optional address-range windows.
- VM page-table state: 16 VM contexts with base, start, and end page-table range registers.
- Aperture state: FB, AGP, system aperture, cacheable DRAM, local HBM, XGMI LFB, and host-mapping ranges.
- Virtualization state: VF FB size/offset, active function identity, VF/PF reset bits, ATS/ATC enable bits, IOMMU/MARC controls, and XGMI GPUIOV enable bits.
- Performance-monitoring state: counter configuration, result selection, trigger controls, low/high counter values, and compare values.
- Translation-assist state: request/response handshaking for translating GPU virtual addresses under a VMID/VFID context.
- RAS/error state: MM_CANE corrected/uncorrected error capture, counters, memory IDs, and error clearing/interrupt control.

Because the header only provides bit positions and masks, it does not define reset values, legal enumerations, access permissions, ordering requirements, or side effects. Those semantics come from hardware documentation and call sites.

## Dependencies

This chunk depends on the rest of the generated MMHUB register package:

- `mmhub_1_8_0_offset.h` supplies the `reg*` register addresses that pair with these field masks.
- Earlier lines in this same header define related field masks for `VM_CONTEXT*_CNTL`, `VM_L2_*`, protection-fault, and invalidate engines 0 through the beginning of engine 5.
- The common AMDGPU register macros require the naming convention `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` to compute field updates.

Primary live consumer observed in this subset is `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`, which directly includes this header. RAS helpers and display register abstraction code indirectly rely on the generated register names and masks remaining synchronized with offset headers and SOC-specific register tables.

## Risks

The highest risk is silent hardware misprogramming if a mask or shift is wrong. These constants drive page-table base programming, system aperture routing, invalidation requests, ATS/ATC enablement, and error reporting; a one-bit drift can corrupt address translation, leave stale TLB entries, break SR-IOV isolation, or hide RAS errors.

Generated repetition is another risk. Many register families are indexed by distance calculations in driver code, for example context address distance and invalidate-engine distance in `mmhub_v1_8_init`. If offsets and masks are regenerated inconsistently, looped programming can target the wrong register even when individual macro names compile.

Several fields are partial physical/logical addresses with implied granularity, commonly 24-bit page fields or low halves shifted from bit 12. Call sites must apply the same address unit assumptions as the hardware. Mixing byte addresses, page numbers, or shifted high/low halves would be difficult to catch at compile time.

The chunk ends at the file `#endif`. Any accidental edit near the end of the generated header can affect include-guard closure and break every C file that includes this MMHUB register definition.

## Unresolved Cross-Chunk References

The `VM_INVALIDATE_ENG5_REQ` definition starts before this chunk; this range only contains its trailing fields and masks. Engines 0 through 4 and the beginning of engine 5 must be read from the previous chunk for a complete invalidate request family audit.

The actual register addresses are not in this file chunk. Pairing these masks with hardware locations requires `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`.

The behavioral meaning of values such as `FLUSH_TYPE`, `PERF_MODE`, `START_TRIGGER`, `STOP_TRIGGER`, `SYSTEM_ACCESS_MODE`, `MTYPE`, `GPA`, `NACK`, and `STU` is not enumerated here. Those value domains must be resolved from hardware documentation, enum headers, or driver call sites.

The direct runtime invalidation request construction is not visible in this chunk. `mmhub_v1_8.c` records base request and ack register offsets, but the generic VM flush machinery that writes request fields likely lives outside this source file.

Only MM_CANE CE/UE status register addresses are visibly consumed by `mmhub_v1_8.c` RAS tables. Decoding of the individual MM_CANE error-status fields, counter semantics, and clear behavior is handled elsewhere or by common RAS code and is not fully inferable from this chunk alone.
