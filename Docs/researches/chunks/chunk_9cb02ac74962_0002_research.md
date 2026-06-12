# Chunk Research: chunk_9cb02ac74962_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 2527-4981

## Scope

This chunk is a generated-style AMD NBIO 7.9.0 register bitfield header slice. It defines C preprocessor constants for field shifts and masks, not executable routines. The visible range contains 2,128 `#define` entries: 1,063 `_SHIFT` constants and 1,065 `_MASK` constants, covering about 324 register/comment groups.

The range begins inside `GDC0_A2S_CNTL_SW2`: the register comment and the first three shifts (`STATIC_VC_ENABLE`, `STATIC_VC_VALUE`, `FORCE_RSP_REORDER_EN`) are before the chunk. It ends inside `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4`: only `DW4__SHIFT` is visible; the matching `DW4_MASK` is on the next line outside the chunk.

## APIs Defined In This Chunk

The public surface is a large set of macro constants named in the pattern:

- `<REGISTER>__<FIELD>__SHIFT`: the low-bit position of a field within a register.
- `<REGISTER>__<FIELD>_MASK`: the bit mask for that field.

Consumers normally combine these with register access helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, or similar AMDGPU macros. This header provides bit positions only; register addresses are in the paired `nbio_7_9_0_offset.h`.

### GDC0 / NGDC / S2A / A2S Control Fields

Lines 2527-2670 define internal NBIO/GDC control and arbitration fields:

- `GDC0_A2S_CNTL_SW2` covers write-chain disable, tag-enable controls, dynamic VC write-chain disable, and read/write weighted round-robin weights. The visible chunk includes the later shifts and all masks, but not the first three shift constants.
- `GDC0_A2S_TAG_ALLOC_0` and `_1` define tag allocation fields for VC0, VC1, VC3, and VC7 read/write paths.
- `GDC0_A2S_MISC_CNTL` exposes message block level, reserved non-posted write credit behavior, response reorder controls, continuous tag FIFO read disables, second-write-data read insertion, minimum read/write tag sets, and WRR large-mode controls.
- `GDC0_SHUB_REGS_IF_CTL` defines register-interface protection/drop controls for non-PF and VF accesses.
- `GDC0_NGDC_MGCG_CTRL`, `GDC0_NGDC_PG_MISC_CTRL`, `GDC0_NGDC_PGMST_CTRL`, and `GDC0_NGDC_PGSLV_CTRL` describe NBIO/GDC clock gating and power gating controls, hysteresis values, deep-sleep permissions, reference-clock-cycle settings, and idle hysteresis per clock domain.
- `GDC0_NBIF_GFX_DOORBELL_STATUS` exposes a 16-bit doorbell-sent status field.
- `GDC0_ATDMA_MISC_CNTL` and `GDC0_S2A_MISC_CNTL` define arbitration modes, VC weights, HDP performance disable, host completion behavior, and write-response arbitration controls.
- `GDC0_NGDC_RESERVED_0` and `_1` are full-width reserved fields.

### PCI Configuration Header And Standard Capabilities

Starting at line 2673, the file enters `addressBlock: aid_nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`. Lines 2674-3216 define masks and shifts for the device/function 0 endpoint configuration space:

- Identity and command/status registers: vendor ID, device ID, command enables (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `SERR_EN`, interrupt disable), status bits, revision/class fields, cache line size, latency, header type, BIST, BARs, CardBus CIS pointer, adapter/subsystem ID, ROM base, interrupt line/pin, min grant, and max latency.
- PCI power management: vendor capability list entries, `PMI_CAP`, and `PMI_STATUS_CNTL` fields for power state, PME enable/status, data select/scale, B2/B3 support, bus power, and PMI data.
- PCIe capability: `PCIE_CAP_LIST`, `PCIE_CAP`, device capability/control/status, link capability/control/status, second-generation device/link capability/control/status, MSI and MSI-X capability fields, message addresses/data/masks/pending bits, table/PBA BIR and offsets.
- Vendor-specific capability header: enhanced capability list and VSEC header fields, plus two scratch registers.

### PCIe VC, AER, Serial Number, Equalization, And Access Control

Lines 3217-3890 continue PCIe extended capability fields:

- Virtual Channel capability/control/status fields for port VC capability, VC arbitration tables, VC0 and VC1 resource capabilities, TC-to-VC mapping, VC enable, VC ID, and negotiation-pending status.
- Device serial number low/high doublewords.
- Advanced Error Reporting fields for uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header log DW0-DW3, and TLP prefix log DW0-DW3.
- BAR enhanced capability fields for BAR1 through BAR6 capability/control, including BAR size supported, resize BAR size, and BAR enable.
- Power budget and Dynamic Power Allocation fields, including data select/data/capability and DPA latency/status/control/substate power allocation entries.
- Secondary PCIe capability fields including link control 3 and lane error status.
- Per-lane 8 GT/s equalization controls for lanes 0-15, each exposing downstream/upstream TX preset and RX preset-hint fields.
- Access Control Services capability/control fields, including source validation, translation blocking, P2P redirect, upstream forwarding, egress control, direct translated P2P, IO request blocking, target access controls, and unclaimed request redirect.
- Address Translation Services capability/control fields for invalidate queue depth, page-aligned request support, global invalidate, relaxed ordering, STU, and ATC enable.

### PRI, PASID, Multicast, LTR, ARI, SR-IOV, DLF, 16GT, 32GT

Lines 3891-4576 define additional PCIe extended capabilities:

- Page Request Interface: capability list, PRI enable/reset, response failure, unexpected group index, stopped status, PASID-required status, outstanding page request capacity, and allocation.
- PASID capability/control: execute permission, privileged mode, maximum PASID width, and corresponding enables.
- Multicast capability/control/address/receive/block fields, including group count, window size request, ECRC regeneration support, base addresses, receive masks, block-all masks, and untranslated-block masks.
- Latency Tolerance Reporting max snoop and no-snoop latency values/scales.
- ARI capability/control fields for MFVC/ACS function groups, next function number, function group selection, and enables.
- SR-IOV fields for capability/control/status, initial/total/current VFs, function dependency link, first VF offset, VF stride, VF device ID, supported/system page size, VF BAR0-BAR5, and migration state array offset.
- Data Link Feature capability/status fields for scaled flow control, data link feature exchange, and local/remote valid bits.
- PCIe 16 GT/s PHY capability fields: link capability/control/status, parity mismatch statuses, and per-lane 16 GT/s equalization control fields for lanes 0-15.
- PCIe margining capability and per-lane margining control/status fields for lanes 0-15.
- PCIe 32 GT/s link capability/control/status fields for highest-rate equalization bypass, no-equalization-needed, modified TS usage modes, equalization status phases, enhanced behavior control receipt, transmitter precoding, and precode request.

### GPU IOV Vendor-Specific Capability

Lines 4577-4981 define GPU IOV vendor-specific capability fields:

- `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV` and `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV` provide capability ID, version, next-pointer, VSEC ID, revision, and length fields.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_SRIOV_SHADOW` appears as a comment only in this chunk; no fields are defined between it and the interrupt-enable register comment.
- Interrupt enable/status fields expose HVVM mailbox transmit-ack and receive-valid bits.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_RESET_CONTROL` exposes `SOFT_PF_FLR`.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW0` defines a mailbox payload/control layout: VF index, transmit message data, transmit valid, receive message data, and receive acknowledge.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1` maps transmit-ack and receive-valid bits for VF0-VF15.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW2` maps transmit-ack and receive-valid bits for VF16-VF30 plus PF transmit-ack and PF receive-valid.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_CONTEXT`, `TOTAL_FB`, `REGION`, and `P2P_OVER_XGMI_ENABLE` define GPU IOV context location/offset/size, frame-buffer availability/consumption, region size/offset, and XGMI peer-to-peer enablement.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_VF0_FB` through `VF30_FB` define per-VF framebuffer size and offset fields.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_OFFSETS` through `OFFSETS4` define scheduler offsets for VCN0-VCN11 and GFX0-GFX7.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW0` through `_DW3` define full 32-bit scheduler doubleword fields. `_DW4` begins at line 4980, but only the shift constant is visible in this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only effective flow is preprocessor symbol availability:

- Include guards for the full file are outside this range.
- Each register comment introduces a cluster of `_SHIFT` constants followed by matching `_MASK` constants.
- Downstream C code includes this header and relies on macro expansion to encode or decode hardware register fields.
- Real runtime behavior occurs in consumers that read, write, poll, or compose MMIO/config-space values using these macros.

The naming convention encodes a data-flow contract: a field's `_SHIFT` and `_MASK` must refer to the same bit slice, and the register prefix must match a register offset macro in `nbio_7_9_0_offset.h` for direct access.

## State And Data Effects

This header has no direct state, storage, functions, or side effects. It only contributes compile-time constants.

When consumed by driver code, these constants can affect hardware-visible state because they select exact bits in NBIO, PCIe, SR-IOV, AER, power-management, clock-gating, doorbell, GPU IOV, and virtualization registers. Important state domains represented by the chunk include:

- NBIO/GDC arbitration, tag allocation, response reordering, power gating, and clock gating.
- PCI command/status, BAR, MSI/MSI-X, PM, PCIe link, device control, VC, AER, ACS, ATS, PRI, PASID, SR-IOV, DLF, margining, equalization, and 16/32 GT/s link state.
- GPU IOV mailbox handshakes, PF/VF reset control, framebuffer partitioning, scheduler offsets, and VF/PF mailbox valid/ack bits.

Because the macros are bare numeric constants, the header itself does not enforce access width, read-only/write-only policy, write-one-to-clear behavior, sequencing, or privilege restrictions.

## Dependencies

- `nbio_7_9_0_offset.h` supplies the register address macros that pair with these shift/mask constants. Examples visible outside this chunk include `regGDC0_A2S_CNTL_SW2`, `cfgBIF_CFG_DEV0_EPF0_COMMAND`, `cfgPCIE_SRIOV_CONTROL`, and `cfgPCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c` include both the offset and shift/mask headers for this IP version.
- The AMDGPU register helper macros and SOC15 access layer are required to turn these constants into reads/writes or field extraction/insertion. Typical helper dependencies include `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_OFFSET`.
- The field meanings depend on AMD NBIO 7.9.0 hardware register specifications and PCIe capability definitions. The header does not contain semantic documentation beyond register and field names.
- Similar generated headers for other NBIO/BIF versions provide comparable names with potentially different masks, shifts, or available registers; cross-version reuse must be checked rather than assumed.

## Risks And Invariants

- The chunk has partial boundary coverage. `GDC0_A2S_CNTL_SW2` cannot be fully reconstructed from this chunk alone because its comment and early shift constants are above line 2527. `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4` cannot be fully reconstructed because the mask is below line 4981.
- Shift/mask pair consistency is critical. A wrong bit position or mask silently corrupts MMIO/config-space field access at compile time and can produce hardware misconfiguration rather than a C type error.
- Many fields are in PCIe capability structures with standardized semantics. Incorrect writes to command, status, link control, MSI/MSI-X, AER, ACS, ATS, PRI, PASID, SR-IOV, or BAR fields can affect enumeration, DMA reachability, interrupt delivery, error handling, IOMMU translation, virtualization, and isolation.
- GPU IOV mailbox and VF framebuffer partition fields are virtualization-sensitive. Misinterpreting `VF*_FB`, HVVM mailbox ack/valid bits, `SOFT_PF_FLR`, or scheduler offsets could break PF/VF coordination or expose isolation bugs.
- Repeated per-lane and per-VF patterns are easy to edit mechanically but hard to review manually. Off-by-one field names, copied masks, or missing fields could compile cleanly and only fail on specific lane/VF configurations.
- Reserved full-width fields (`GDC0_NGDC_RESERVED_0/1`) should not be treated as safe writable scratch space without external hardware documentation.
- The `L` suffix makes these constants long integer literals. Consumers should avoid assumptions about signedness or width beyond the intended 32-bit register field use.
- Comments such as `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_SRIOV_SHADOW` without visible field macros may indicate an intentionally empty register, reserved layout, or fields defined in another version. Consumers should verify against the offset/default headers and hardware spec before assuming no bits exist.

## Unresolved Cross-Chunk References

- Lines 2523-2526 contain the `GDC0_A2S_CNTL_SW2` register comment and the first three shift constants; they are outside this chunk but needed for a complete per-register report.
- Line 4982 contains `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4__DW4_MASK`; it is outside this chunk but needed to complete the last visible register.
- The full include guard, license block, earlier NBIO registers, later GPU IOV scheduler doublewords, and final `#endif` are outside this range.
- Register offsets, base indexes, and config-space aliases are in `nbio_7_9_0_offset.h`, not in this chunk.
- Reset/default values, if present for this IP block, are not visible in this chunk.
- Actual read/write call sites and sequencing rules live in the AMDGPU NBIO/RAS implementation files and in shared register helper macros, not in this header slice.
