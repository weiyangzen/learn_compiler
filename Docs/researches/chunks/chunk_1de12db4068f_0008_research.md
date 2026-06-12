# Chunk Research: chunk_1de12db4068f_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 17133-19673

## Scope

This chunk is a generated AMD NBIO 6.1 shift/mask header slice. It contains only C preprocessor field-layout constants: `*_SHIFT` bit positions and `*_MASK` bit masks for NBIO, BIF, RCC, GDC, SYSHUB, SION, SHUB reset/RAS, and SWDS1 PCI configuration registers. There are no functions, structs, enums, inline helpers, executable statements, include directives, or preprocessor conditionals in the requested range.

The range starts in the tail of a PCIe/link/LTR region with `PCIE_LC_CNTL2`, `PCIEP_STRAP_MISC`, and `LTR_MSG_INFO_FROM_EP`. It then covers 12 visible generated address blocks:

- `nbio_nbif_rcc_pf_0_BIFPFVFDEC1[13440..14975]`
- `nbio_nbif_rcc_pf_0_BIFDEC1[13440..14975]`
- `nbio_nbif_bif_bx_pf_BIFDEC1[13440..14975]`
- `nbio_nbif_bif_bx_pf_BIFPFVFDEC1`
- `nbio_nbif_gdc_GDCDEC[14976..15487]`
- `nbio_nbif_rcc_pf_0_BIFDEC2`
- `nbio_nbif_gdc_GDCDEC`
- `nbio_nbif_syshub_mmreg_direct_syshubdirect`
- `nbio_nbif_nbif_sion_SIONDEC`
- `nbio_nbif_gdc_rst_GDCRST_DEC`
- `nbio_nbif_gdc_ras_gdc_ras_regblk`
- `nbio_nbif_bif_cfg_dev0_swds_bifcfgdecp`

Within this slice there are 1058 shift macros and 1055 mask macros across 392 register-name prefixes. The small mismatch is because the requested range ends before the final three `BIF_CFG_DEV0_SWDS1_LINK_CNTL` mask definitions that continue after line 19673.

## APIs And Data Defined

The public API is the macro naming contract used by AMDGPU register access code. For a register field `REG__FIELD`, consumers use `REG__FIELD__SHIFT` to place or extract values and `REG__FIELD_MASK` to preserve or isolate bits. The chunk does not provide addresses; those come from sibling offset headers and `mm...`/`reg...` macros.

The initial PCIe fields provide:

- `PCIE_LC_CNTL2__LC_LINK_BW_NOTIFICATION_DIS`, bit 27, for link bandwidth notification suppression.
- `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN`, bit 10, for multifunction strap state.
- `LTR_MSG_INFO_FROM_EP__LTR_MSG_INFO_FROM_EP`, full 32-bit LTR message payload.

The RCC/PF register families define fields for:

- SR-IOV and doorbell access status/control: `RCC_PF_0_0_RCC_ERR_LOG`, `RCC_PF_0_0_RCC_DOORBELL_APER_EN`, `RCC_PF_0_0_RCC_IOV_FUNC_IDENTIFIER`, and `RCC_ERR_INT_CNTL`.
- Configuration sizing and apertures: `RCC_PF_0_0_RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_F0_BASE`, `RCC_CONFIG_APER_SIZE`, `RCC_CONFIG_REG_APER_SIZE`, `RCC_XDMA_LO`, and `RCC_XDMA_HI`.
- PCIe/root-complex behavior: `RCC_BUS_CNTL`, `RCC_CONFIG_CNTL`, `RCC_VDM_SUPPORT`, peer register ranges, peer FB offsets, bus-number capture/list/update controls, requester-ID restore, LTR switch control, and arbitration.
- MSI-X vector table/PBA layout under `RCC_PF_0_GFXMSIX_VECT0_*` through `VECT2_*` and `RCC_PF_0_GFXMSIX_PBA`.

The BIF/BX register families define fields for:

- Global bus, VGA, PMI, INTx, ECRC, zero-byte-enable, and flush behavior in `BUS_CNTL`.
- Reset and config access control in `BX_RESET_EN`, `BX_RESET_CNTL`, and `MM_CFGREGS_CNTL`.
- Interrupt handling in `INTERRUPT_CNTL`, `INTERRUPT_CNTL2`, and doorbell interrupt controls.
- Clock request pad programming in `CLKREQB_PAD_CNTL`, plus per-pad variants `BIF_PERSTB_PAD_CNTL`, `BIF_PX_EN_PAD_CNTL`, `BIF_REFPADKIN_PAD_CNTL`, and `BIF_CLKREQB_PAD_CNTL`.
- Feature switches in `BIF_FEATURES_CONTROL_MISC`, including endpoint request/completion disables, atomic error interrupt disable, FLR pending checks, and self-ring GPA aperture checking.
- Doorbell setup in `BIF_DOORBELL_CNTL`, `BIF_DOORBELL_INT_CNTL`, global aperture lower/upper pairs, SDMA/IH/MMSCH doorbell ranges, and doorbell fence controls.
- BACO and power-related state in `BACO_CNTL`, `BIF_BACO_EXIT_TIME0`, `BIF_BACO_EXIT_TIMER1` through `TIMER4`, `MEM_TYPE_CNTL`, `SMU_BIF_VDDGFX_PWR_STATUS`, and `BIF_VDDGFX_*` lower/upper compare windows.
- HDP coherency and flush signaling in `REMAP_HDP_*`, `BIF_RB_*`, `BIF_BX_PF0_HDP_*`, `BIF_BX_PF0_GPU_HDP_FLUSH_REQ`, and `BIF_BX_PF0_GPU_HDP_FLUSH_DONE`.
- PF0 virtualization/mailbox state in `BIF_BX_PF0_BIF_BME_STATUS`, `BIF_BX_PF0_BIF_ATOMIC_ERR_LOG`, self-ring GPA aperture registers, transaction pending flags, transmit/receive mailbox dwords, mailbox control/int enable, and `BIF_BX_PF0_BIF_VMHV_MAILBOX`.

The GDC, SYSHUB, and SION families define fields for:

- GDC SDP port control, reserved registers, SHUB register filtering, doorbell range windows, and `S2A_MISC_CNTL` / `GDC1_S2A_MISC_CNTL`.
- SYSHUB deep-sleep and clock gating controls for SOCCLK and SHUBCLK, including per-HST and per-DMA client deep-sleep allow bits, timers, bgen bypass/immediate controls, MGCG modes, and clock-gating hysteresis fields.
- SYSHUB DMA/HST QoS and client controls across repeated `DMA_CLK0`, `DMA_CLK1`, and `HST_CLK0` switch/client registers. These expose FLR-on-reset, link-reset-on-reset, static QoS override, read/write weighted round-robin weights, and QoS min/max fields.
- SYSHUB transaction idle status for HST and DMA clients, a high-priority timer, scratch/mask registers, and NIC400 read/write issuing override bits.
- SION bandwidth/credit programming for clients `CL0` through `CL5`, with 64-bit values split into low/high 32-bit register pairs for read responses, write responses, requests, time slots, burst targets, and request/data/read-response/write-response pool credit allocation.
- `SION_CNTL_REG0` and `SION_CNTL_REG1`, which expose clock soft-override bits, cg_en fields, and clock-control selectors.

The SHUB reset and GDC RAS families define fields for:

- PF/VF FLR reset selection in `SHUB_PF_FLR_RST` and `SHUB_PF0_VF_FLR_RST`.
- GFX driver/VPU and link reset bits, hard/soft reset enable bits, SDP port reset, and reset timing/trail control.
- `GDC_RAS_LEAF0_CTRL` through `GDC_RAS_LEAF5_CTRL`, each with the same poison/parity detect, error-event, stall, received, sent, and egress-stalled field pattern.

The final SWDS1 PCI configuration-space block defines standard and PCIe capability field layouts for a downstream/bridge-style function:

- Identity/class/header fields: vendor ID, device ID, revision, programming interface, subclass, base class, cache line, latency, header, BIST, BAR1, bus numbers, IO/memory/prefetchable windows, capability pointer, interrupt line/pin, and bridge control.
- Command/status fields: IO/memory enable, bus mastering, SERR, interrupt disable, capability-list status, parity/abort/system-error status, and secondary status.
- PM capability fields: capability-list header, PM version, PME support, power state, PME enable/status, data select/scale, B2/B3 support, and bus power enable.
- PCIe capability fields: PCIe capability header, device type, slot implemented, interrupt message number, device capabilities, device control/status, link capabilities, and the first portion of link control.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is source order: generated comment headings name a register, followed by all of that register's field shift constants and mask constants. Repeated register families follow predictable patterns, such as:

1. Low/high register pairs for 64-bit values, for example SION burst/slot/credit and VDDGFX aperture bounds.
2. Status/control pairs, for example HDP flush request/done and mailbox valid/ack flags.
3. Repeated per-client or per-leaf blocks, for example `SYSHUB_MMREG_DIRECT_DMA_CLK*_*_CL*_CNTL` and `GDC_RAS_LEAF*_CTRL`.
4. PCI config-space fields in conventional config header order near the end of the range.

Typical runtime flow is indirect. A C source includes this header, uses offset macros from the matching NBIO 6.1 offset header to select a register, and uses these shift/mask macros through helpers such as `WREG32_FIELD15`, read-modify-write logic, or manual bit extraction. For example, `nbio_v6_1.c` includes this header and uses `RCC_PF_0_0_RCC_CONFIG_MEMSIZE`, `RCC_PF_0_0_RCC_DOORBELL_APER_EN__BIF_DOORBELL_APER_EN`, and `BIF_BX_PF0_GPU_HDP_FLUSH_DONE__CP*/SDMA*` masks in surrounding code.

## State And Data Effects

This chunk has no mutable software state and performs no reads or writes. Its constants describe hardware-visible bit layout. State effects happen only in consumers that use these macros to access registers.

The state represented by these bitfields includes:

- PCIe/NBIO link, bus, reset, power, LTR, MSI-X, and error-reporting state.
- Doorbell routing, aperture, interrupt, fence, and per-engine range configuration.
- HDP flush request/done state for CP0 through CP9 and SDMA0/SDMA1.
- SR-IOV/PF/VF reset and mailbox state used by virtualization paths.
- BACO, VDDGFX, deep-sleep, MGCG, clock-gating, and QoS control state.
- SION scheduling and credit-allocation state.
- SHUB reset and GDC RAS poison/parity state.
- PCI config-space command/status/capability state for the `BIF_CFG_DEV0_SWDS1` function.

Because many masks cover control bits, an incorrect consumer write can change hardware behavior immediately: disabling interrupts, enabling reset paths, altering PCI command bits, changing QoS/clock-gating, or acknowledging/clearing status. The header itself only makes those operations possible.

## Dependencies

- This header is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, and Vega powerplay include aggregators `vega10_inc.h` and `vega12_inc.h`.
- The macros depend on matching offset/address macros from sibling generated NBIO 6.1 headers, especially `nbio_6_1_offset.h`. This chunk has field layout but not register addresses or base indexes.
- AMDGPU register helpers provide the runtime access mechanism. In-tree examples include `RREG32_SOC15`, `WREG32_FIELD15`, `SOC15_REG_OFFSET`, `RREG32_PCIE`, and `WREG32_PCIE`, though the helpers are outside this chunk.
- The macro spellings are part of the generated AMD register-header ABI. Consumers may rely on exact register and field tokens for helper macro token-pasting.
- Hardware and PCIe specifications provide semantic constraints for fields such as command/status, PCIe device/link capability/control, MSI-X vector control, PM state, RAS status, reset enables, and FLR behavior. This header records bit positions but not legal sequences or default values.
- Sibling ASIC-generation headers contain similarly named fields for related NBIO/NBIF versions; this chunk should not be generalized across generations without checking the matching offset and mask header pair.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can redirect a read-modify-write to a neighboring hardware control bit.
- Shift/mask pairs must remain consistent. For every full field, the mask width and position should match the field shift. The requested range itself is incomplete at the end: `BIF_CFG_DEV0_SWDS1_LINK_CNTL` has shifts and its first seven masks visible, while masks for `HW_AUTONOMOUS_WIDTH_DISABLE`, `LINK_BW_MANAGEMENT_INT_EN`, and `LINK_AUTONOMOUS_BW_INT_EN` continue after line 19673.
- Register field names with similar meanings are not interchangeable. For example, RCC bus controls, BIF bus controls, GDC/GDC1 doorbell ranges, and SOCCLK/SHUBCLK SYSHUB controls use parallel names but represent different address blocks or clock domains.
- Several fields are status/clear or valid/ack handshakes, such as doorbell interrupt clear/status, mailbox valid/ack, RAS received/sent bits, and HDP flush request/done. Consuming code must respect hardware-specific read/write semantics not expressed here.
- Full-width masks such as `0xFFFFFFFFL` should not be assumed to mean arbitrary software storage. They often represent complete hardware payload registers, aperture bounds, mailbox data, or reserved fields.
- Low/high split fields require coordinated access by consumers. Examples include VDDGFX lower/upper windows, doorbell aperture base high/low, SION 64-bit split values, MSI-X address low/high, and PCI prefetchable/IO upper windows.
- Reset and FLR fields can affect device availability. Misusing `BX_RESET_EN`, `SHUB_*RST*`, `SHUB_PF0_VF_FLR_RST`, or related SYSHUB `FLR_ON_RS_RESET_EN` bits can reset blocks or functions unexpectedly.
- PCI config field masks use mixed widths, including 8-bit, 16-bit, and 32-bit masks. Consumers must use the correct access width and offset from the paired offset header.
- Generated style and exact token names should be preserved. Manual edits risk divergence from AMD's authoritative register database and may break token-pasting helpers or out-of-tree code.

## Unresolved Cross-Chunk References

- Lines before 17133 contain the start of the surrounding PCIe/link/LTR register region and likely the preceding fields for `PCIE_LC_CNTL2` or related PCIe registers.
- The `BIF_CFG_DEV0_SWDS1_LINK_CNTL` register continues after line 19673 with the remaining three mask definitions, followed by `BIF_CFG_DEV0_SWDS1_LINK_STATUS` and later PCIe capability/config fields.
- Register addresses, base indexes, reset defaults, and default masks are outside this slice in sibling generated headers.
- Runtime sequencing for LTR, doorbell programming, BACO entry/exit timers, HDP flush, FLR/reset, mailbox handshakes, SYSHUB clock/power transitions, SION credit programming, and RAS handling is outside this header.
- Direct in-tree usage was visible for a subset of macros in `nbio_v6_1.c`, but many definitions in this slice appear to be exported generated surface for completeness, diagnostics, future code, or out-of-tree users rather than directly referenced in the searched C sources.
