# Chunk Research: chunk_79980dc78f36_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 34284-36724

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header fragment. It contains preprocessor constants only: no functions, types, executable statements, or direct register access helpers. Each macro follows the hardware-register naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.

The companion address/register-name definitions are expected elsewhere, commonly in the matching `nbio_7_2_0_offset.h`/related generated headers and in adjacent chunks of this same mask header.

## APIs And Macro Families

### BIF/BX0 and PF0 controls

Lines 34284-34703 expose BIF/BX register fields for slave-transaction pending status, memory-type control, NBIF graphics address LUTs, HDP remap flush controls, and a BIF ring buffer:

- `BIF_BX0_BIF_SLV_TRANS_PENDING_VF__BIF_SLV_TRANS_PENDING_*` starts mid-register at the chunk boundary and masks bits 0-30.
- `BIF_BX0_NBIF_GFX_ADDR_LUT_CNTL` has enable, MSI address mode, and broadcast-mode bits.
- `BIF_BX0_NBIF_GFX_ADDR_LUT_0` through `_15` each define a 24-bit `ADDR` field.
- `BIF_BX0_REMAP_HDP_MEM_FLUSH_CNTL` and `_REG_FLUSH_CNTL` define an aligned address field at bits 2-18.
- `BIF_BX0_BIF_RB_CNTL`, `_BASE`, `_RPTR`, `_WPTR`, and writeback-address registers define ring-buffer enablement, sizing, writeback, arbitration, overflow, and pointer/address fields.
- The `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1:1` address block contributes PF0 BME/atomic error logs, self-ring doorbell GPA aperture base/control, HDP coherency flush/invalidate controls, per-engine HDP request/done bitmaps, PF0 transaction-pending bits, and an address-LUT bypass bit.

The GPU HDP request/done registers use a repeated 32-bit engine bitmap layout: `CP0`-`CP9`, `SDMA0`-`SDMA1`, and `RSVD_ENG0`-`RSVD_ENG19` map one bit per engine. The same bitmap pattern appears for `GPU_HDP_FLUSH_ONLY_REQ`, `GPU_HDP_INVALIDATE_ONLY_REQ`, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE`.

### RCC EPF0 MSI-X vectors

Lines 34706-34878 define the `nbio_nbif0_rcc_dev0_epf0_BIFDEC2` block for graphics MSI-X table state:

- Vectors 0-3 each have low address, high address, message data, and control/mask-bit fields.
- For each vector, `_1` and `_2` suffixed replicas are present for the address/data/control/PBA views.
- Low message addresses are 4-byte aligned (`MSG_ADDR_LO` shift 2, mask `0xFFFFFFFC`); high addresses and data are full 32-bit fields.
- `RCC_DEV0_EPF0_0_GFXMSIX_PBA`, `_PBA_1`, and `_PBA_2` expose pending bits 0-3.

### GDC control, doorbells, arbitration, and DPM counters

Lines 34880-35035 define `nbio_nbif0_gdc_GDCDEC` fields:

- `GDC0_NGDC_SDP_PORT_CTRL` and SOCCLK variants cover disconnect hysteresis, OBFF urgent early wakeup, ATDMA response-pool count, and reserved credits for VC0/VC5/VC6.
- `GDC0_SHUB_REGS_IF_CTL` can disable setting errors when non-PF MMREG requests are dropped.
- Doorbell status/ranges are defined for NBIF GFX, SDMA0, IH, VCN0, and RLC. Range registers share `OFFSET` at bits 2-11 and `SIZE` at bits 16-20.
- `GDC0_ATDMA_MISC_CNTL` defines arbitration mode and WRR weights for VC6/VC0/VC1.
- `GDC0_BIF_DOORBELL_FENCE_CNTL` gates fence handling for CP, SDMA0/1/2/3/4/5, RLC, and once-trigger behavior.
- `GDC0_S2A_MISC_CNTL` defines 64-bit doorbell support disables for SDMA/CP/RLC plus ATM/RB/HSTR/WRSP arbitration modes.
- `GDC0_SHUBCLK_DPM_CTRL`, read/write weights, and read/write counters expose dynamic power management accounting fields.

### SysHub MMREG and host clock controls

Lines 35038-35080 define `nbio_nbif0_syshub_mmreg_syshubdirect` fields:

- `OBFF_EMU_CFG_SOCCLK` controls OBFF emulated DMA and ATHUB urgent mode.
- `HST_CLK*_SW*_CL*_CNTL` registers repeat `FLR_ON_RS_RESET_EN` and `LKRST_ON_RS_RESET_EN` bits for several host-clock switch/class instances.
- `OBFF_EMU_CFG_SHUBCLK` exposes `URGENT_MERGE_CTRL0`.
- `OBFF_EMU_CFG_NICCLK` appears as a register comment with no fields in this chunk.

### GDC RAS register block

Lines 35085-35594 define `nbio_nbif0_gdc_ras_gdc_ras_regblk`, split into SOC, SHUB, and NIC domains:

- Each domain has an `*_ERR_RSP_CNTL` register with read-response bypass, accumulation selection, forced error-response enable/data, status accumulation, and data-status accumulation fields.
- Each domain has central status bits for L2C/C2L egress-stall and error-event detection.
- `GDCSOC` has leaf 0-5 control/status registers, `GDCSHUB` has leaf 0-3, and `GDCNIC` has leaf 0-2.
- Leaf control registers share a common field template: error-event detect enable, poison error-event/stall enable, parity error-event/stall enable, received-error-event error/stall enable, plus propagation enable bits for error event and egress stall.
- Leaf status registers share a common field template: error-event received, poison/parity error detected, generated error/stall status, and propagated error/stall status.

### GDC reset controls

Lines 35596-35680 define `nbio_nbif0_gdc_rst_GDCRST_DEC` fields:

- `SHUB_PF_FLR_RST` has reset bits for device/function combinations: DEV0 PF0-PF7, DEV1 PF0-PF1, and DEV2 PF0-PF2.
- `SHUB_GFX_DRV_VPU_RST` exposes `GFX_DRV_MODE1_RST`.
- `SHUB_LINK_RESET` exposes reset bits for link ports P0-P3.
- `SHUB_HARD_RST_CTRL` and `SHUB_SOFT_RST_CTRL` share reset enable bits for COR, REG, STY, SDP port, and SION AON reset paths.
- `SHUB_SDP_PORT_RST` covers individual SDP-port reset lines for NBIF/SION, ATHUB host/DMA, ATDMA, MP4SDP, GDC host, NTB host/DMA, and SION AON.

### Root-complex PCI configuration space

Lines 35683-36724 define the start and most of `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, exposing PCI/PCIe root-complex configuration-space fields for device 0 root complex 0:

- Basic PCI header fields include vendor/device ID, command/status, revision/class/prog-if, cache line, latency, header type, BIST, BARs, bridge bus numbering, IO/memory/prefetchable windows, interrupt line/pin, bridge controls, and extended bridge control.
- Power-management capability fields include capability list entries, PM capability bits, PME controls/status, B2/B3 support, bus-power enable, and PMI data.
- PCIe capability fields include device, link, slot, root, device2/link2/slot2 registers, with fields for payload/read request sizing, FLR, error reporting, link speed/width, link retrain/control/status, hotplug/slot indicators, CRS, atomic operations, ARI, LTR, OBFF, 10-bit tags, end-to-end TLP prefixes, and emergency power reduction.
- MSI capability fields include MSI enable/multi-vector controls, 64-bit support, per-vector masking capability, extended message data capability/enable, MSI message address/data, and 64-bit data variants.
- SSID and MSI-map capability fields expose subsystem IDs and MSI-map enable/fixed/type bits.
- Vendor-specific enhanced capability fields include VSEC list/header metadata and two 32-bit scratch registers.
- PCIe virtual-channel capability fields include VC capability list, port VC caps/control/status, and VC0/VC1 resource caps/control/status.
- Device serial number enhanced capability exposes low/high 32-bit serial-number halves.
- Advanced Error Reporting fields include enhanced capability metadata; uncorrectable error status/mask/severity; correctable error status/mask; AER capability/control; four TLP header log registers; root error command/status/source ID; and four TLP prefix log registers.
- Secondary PCIe enhanced capability fields include link control 3, lane error status, and lane 0-4 equalization control fields.

The chunk ends at the comment for `BIF_CFG_DEV0_RC0_PCIE_LANE_5_EQUALIZATION_CNTL`; its actual field macros fall outside this range.

## Control Flow

There is no runtime control flow in this chunk. The operational flow is external:

1. Driver code includes the generated NBIO mask header and a companion register-offset header.
2. Code constructs register values by shifting field values by `__SHIFT` and masking with `_MASK`, or by testing masked status bits after MMIO/config-space reads.
3. Hardware behavior is driven by the register writes and reads performed by consumers elsewhere in the AMDGPU driver.

Observable sequencing implied by field families includes request/done polling for HDP flushes, status/mask/severity programming for PCIe AER, enable/status patterns for RAS leaves, and reset-enable/reset-line control for SHUB/GDC paths, but this header itself does not implement those sequences.

## State

The state represented here is hardware and PCI configuration state, not C data state:

- BIF ring-buffer configuration and read/write pointers.
- LUT entries and bypass/enabled state for NBIF graphics address translation.
- HDP flush/invalidate request and completion bits per CP/SDMA/reserved engine.
- Doorbell address apertures, doorbell ranges, fence enablement, and doorbell status.
- ATDMA/GDC/SHUB arbitration, credit, DPM weight, and counter fields.
- RAS error-response control, central status, leaf control, and leaf status for SOC/SHUB/NIC domains.
- Function-level, link, hard, soft, and SDP-port reset state.
- PCI root-complex command/status, bridge windows, capabilities, MSI, VC, AER, link training/equalization, and error-log state.

Many fields are status or write-one-to-clear by hardware convention, but the clear semantics are not encoded by these macros. Examples visible here include `CLEAR_*` fields in BME/atomic error logs and PCI/PCIe status/error registers.

## Dependencies

- Consumers depend on exact macro spelling generated from AMD hardware register descriptions. Renaming or normalizing these identifiers would break driver call sites.
- Correct use depends on matching register offsets and register-index definitions outside this chunk. This file supplies only masks/shifts.
- Semantics depend on PCI/PCIe capability layout and AMD NBIO/GDC hardware documentation. The header does not document reset ordering, polling timeouts, side effects, or read/write permissions.
- Repeated layouts imply generated consumers may use pattern-based code or table-driven register definitions, but no such consumers are visible in this chunk.

## Risks

- Boundary risk: the chunk starts in the middle of `BIF_BX0_BIF_SLV_TRANS_PENDING_VF` and ends at the start of `BIF_CFG_DEV0_RC0_PCIE_LANE_5_EQUALIZATION_CNTL`; both complete register definitions require adjacent chunks.
- Width risk: masks use both 16-bit-looking and 32-bit-looking constants with `L` suffixes. Consumers must preserve unsigned-width behavior when combining masks such as `0x80000000L`.
- Alignment risk: address fields with shift 2 and masks ending in `...FFFC` require callers to supply aligned values or use established field-prep helpers.
- Repetition risk: per-engine HDP bitmaps, MSI-X vector replicas, RAS leaf replicas, and lane equalization replicas are easy places for off-by-one or wrong-instance macro use in consumers.
- Hardware-side-effect risk: reset, error-clear, AER status, and request/done fields may have write-one-to-clear, self-clearing, or sequencing semantics that are not inferable from mask names alone.
- Generated-header risk: manual edits to this file would likely be lost or diverge from the generated register database.

## Unresolved Cross-Chunk References

- The comment/register header for `BIF_BX0_BIF_SLV_TRANS_PENDING_VF` is before line 34284, so the owning address block and preceding related fields are outside this chunk.
- The `BIF_CFG_DEV0_RC0_PCIE_LANE_5_EQUALIZATION_CNTL` comment is at line 36724, but its shift/mask definitions are outside this chunk.
- Matching offset/address macros for every register in this chunk are outside this file range.
- Consumers that program these fields are outside this header and must be consulted to determine actual initialization order, polling loops, reset sequencing, and error-handling policy.
