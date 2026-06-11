## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMD GC 9.2.1 register bitfield header. It defines C preprocessor `*_SHIFT` and `*_MASK` constants for hardware registers; there are no functions, structs, includes, or executable logic visible in this slice.

Important visible register groups:

- Clock-gating/throttling controls dominate the first half: `CGTT_*_CLK_CTRL`, `*_CGTT_*`, `CGTS_CU15_TCPI_CTRL_REG`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, and `SQ_POWER_THROTTLE*`.
- Common CGTT pattern: `ON_DELAY` at bits `0:3`, `OFF_HYSTERESIS` at bits `4:11`, then block-specific `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE*`, `CORE_OVERRIDE`, `REG_OVERRIDE`, or `REG_CLK_OVERRIDE` fields in upper bits.
- Shader/compute-unit forcing registers split shader engines into halfwords: `SQ_*_CLK_CTRL__FORCE_CU_ON_SH0_MASK` is `0x0000FFFFL`, `SH1_MASK` is `0xFFFF0000L`.
- `gc_utcl2_vmsharedhvdec` defines SR-IOV/virtualization VM fields: `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`, `VM_PCIE_ATS_CNTL_VF_0` through `VF_15`, `MC_SHARED_ACTIVE_FCN_ID`, and `MC_VM_XGMI_GPUIOV_ENABLE`.
- MARC/IOMMU fields are present: `VM_IOMMU_MMIO_CNTRL_1__MARC_EN`, `MC_VM_MARC_BASE_*`, `MC_VM_MARC_RELOC_*`, `MC_VM_MARC_LEN_*`, `VM_IOMMU_CONTROL_REGISTER__IOMMUEN`, and `VM_PCIE_ATS_CNTL__ATC_ENABLE`.
- `gc_hypdec` covers hypervisor-visible microcode and virtualization control: `CP_HYP_*_UCODE_ADDR/DATA/CHKSUM`, `RLC_GPU_IOV_*`, `GRBM_*_SR_*`, CAM remap registers, timers, doorbell status/set/clear, VF masks, semaphores, SDMA status, reset requests, interrupt controls, and scratch registers.
- `gccacind` defines CAC controls, weights, accumulators, and overrides: `GC_CAC_CNTL`, `GC_CAC_WEIGHT_*`, `GC_CAC_ACC_*`, and `GC_CAC_OVRD_*`. The chunk ends mid-definition at `//GC_CAC_OVRD_TCP`, so the file continues beyond the visible text.

Dependencies are implicit: users must combine these masks/shifts with register address definitions from companion ASIC register headers and with AMDGPU register access helpers. The header itself only supplies bit layout constants.

Integration role: this file is ABI/hardware-contract data for the AMD DRM driver. Driver code can read-modify-write MMIO registers by applying these masks and shifts rather than hardcoding bit positions. Correctness depends on exact correspondence with the GC 9.2.1 hardware spec.

Risks:

- Any incorrect mask or shift can program the wrong hardware bit, especially dangerous for clock gating, power throttling, IOMMU/ATS, SR-IOV, firmware upload, or reset/doorbell controls.
- Many fields touch reserved bits; callers must preserve reserved bits during updates unless hardware documentation says otherwise.
- Constants use `L` suffixes; consumers should avoid signed-width surprises and typically operate on unsigned 32-bit values.
- Repeated VF and per-block definitions invite copy/paste mistakes in generated data or in call sites selecting the wrong VF/block index.
- This is a partial chunk, so include guards, file provenance, adjacent register definitions, and the completion of `GC_CAC_OVRD_TCP` are not visible.

Study notes: read this as a register schema, not as behavior. The most important pattern is `value = (reg & ~MASK) | ((field << SHIFT) & MASK)`, with care to preserve unrelated and reserved fields. The address block comments are useful boundaries: clock/power controls, UTCL2 VM/shared virtualization, hypervisor/RLC GPU IOV, and CAC telemetry/override registers.
