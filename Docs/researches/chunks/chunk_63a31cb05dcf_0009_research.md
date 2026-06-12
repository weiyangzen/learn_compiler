# Chunk Research: chunk_63a31cb05dcf_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 20134-22608

## Scope

This chunk is a generated-style AMD NBIF 6.3.1 register shift/mask header slice. It contains C preprocessor constants only: `#define` entries for register bit-field `__SHIFT` values and matching `_MASK` values. There are no functions, structs, enums, inline helpers, loops, branches, or runtime statements in this range.

The range starts in the middle of `BIF_PASID_ERR_CLR`, after its register comment and after the `DEV0_F0` shift. It ends in the middle of `BIF_BX_PF1_GPU_HDP_FLUSH_REQ`, after shifts through `RSVD_ENG5` and before the rest of that register's shifts and all local masks. Chunk-local analysis therefore has incomplete register groups at both boundaries.

Within the requested lines there are 2,137 `#define` directives: 1,077 visible shift macros and 1,060 visible mask macros. The mismatch is expected from the partial first and last registers.

## APIs and Register Surfaces

The API exposed by this chunk is the generated macro namespace used by AMDGPU NBIF/NBIO code. Field macros follow the usual form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are intended to be paired with matching register offset macros from `nbif_6_3_1_offset.h` and consumed through direct bit operations or helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.

Major register surfaces visible in this chunk:

- PASID and virtual-wire control tail: the end of `BIF_PASID_ERR_CLR`, `NBIF_VWIRE_CTRL`, SMN and SDP virtual-wire voltage-change disable/reset/trigger controls, posted/block-level controls, and LCLK clock/deep-sleep controls.
- SMN master and endpoint transaction controls: `SMN_MST_CNTL0`, `SMN_MST_EP_CNTL1`, and `SMN_MST_EP_CNTL2` define arbitration, zero-byte-enable behavior, posted-mask behavior, and multi-transaction-ID disable fields for upstream and downstream paths.
- SHUB timeout detection and sync flood surfaces: `NBIF_SHUB_TODET_*` registers expose client control/status and sync-flood bits.
- BIFC fabric and A2S controls: SDP/GMI/SST pool credit allocation, early wakeup, MMIO/DMA performance high-half counters, common count enable/FSM/value, A2S SDP port controls, software controls, miscellaneous parity or credit controls, and tag allocation registers.
- `nbif_bif_ras_bif_ras_regblk`: `BIFL_RAS_CENTRAL_CNTL`, `BIFL_RAS_CENTRAL_STATUS`, four RAS leaf control/status register pairs, IOHUB RAS interrupt control, and virtual-wire reporting from IOHUB.
- RCC downstream/downport/endpoint blocks: `RCC_DWN_DEV0_*`, `RCC_DWNP_DEV0_*`, and `RCC_EP_DEV0_*` registers cover PCIe scratch/control/config/bus/RX/TX/LTR/DPA/PME/strap/error/speed/link fields for the dev0 path.
- `nbif_rcc_dev0_BIFDEC1`: RCC error interrupt, BACO control, reset enable, VDM support, margining parameters, GPUIOV and host VM enablement, console IOV layout, peer register and framebuffer ranges, bus/config aperture controls, XDMA address fields, feature controls, bus number lists, host bus capture, dev/function lists, link controls, requester ID restore, LTR switch control, and MH arbitration.
- `nbif_bif_bx_SYSDEC`: BIF_BX1 PCIe index/data windows, SBIOS/BIOS/driver/firmware scratch registers, legacy RLC/VCE/UVD interrupt placeholders, GFX MMIO register CAM address/remap arrays, CAM completion controls, and scratch register banks.
- `nbif_bif_bx_pf_SYSPFVFDEC`: PF1 MMIO and RSMU indirect index/data windows.
- `nbif_bif_bx_BIFDEC1`: BIF_BX1 strap, MM indirect access, bus control, reset, interrupt control, clock request pad control, feature control, HDP atomic control, doorbell controls, FB enable, interrupt control, VF transaction pending, BACO control, BACO exit timers, memory type control, VF register-write/doorbell/FB enable and status bitmaps, HDP remap controls, BIF ring-buffer controls, mailbox index, MP1 interrupt control, pad controls, PCIe parameter save/restore, and S5 memory power controls.
- `nbif_bif_bx_pf_BIFPFVFDEC1`: PF1 BME status, atomic error log, self-ring doorbell aperture base/control, HDP coherency flush/invalidate controls, and the beginning of PF1 GPU HDP flush request engine bitmap.

## Control Flow

There is no executable control flow in this chunk. The only ordering is textual and generated: register comments precede groups of shift macros and mask macros, and `// addressBlock:` comments divide hardware register blocks.

The implicit consuming flow is:

1. A source file includes `nbif_6_3_1_offset.h` and this `nbif_6_3_1_sh_mask.h` header.
2. Driver code names a register field through token-pasting helpers or direct constants.
3. A value is shifted by the `__SHIFT` macro and constrained or extracted with the matching `_MASK` macro.
4. Hardware behavior occurs only when downstream code uses the computed value in MMIO, SMN, PCIE, or SOC15 reads/writes.

In-tree context visible outside this chunk shows `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` directly including this header with the matching offset header. Related NBIO-version implementations use the same macro families for framebuffer access enablement, interrupt control, indirect PCIe/RSMU access offsets, self-ring doorbell aperture programming, HDP flush offsets, and RAS status handling.

## State Model

This chunk describes hardware register bit layout, not software-owned state.

- Virtual-wire state includes enable/disable bits, reset delay counts, posted behavior, block levels, voltage-change set disable/reset/trigger bits, and write-trigger disable bits across SMN and SDP paths.
- Clock and power state includes NBIF LCLK MGCG enable/mode/hysteresis/disables, SRAM fine-grain clock gating, LCLK deep-sleep enables, deep-sleep allowance for ATHUB/USB, and deep-sleep timer fields.
- SMN and BIFC transport state includes arbitration, byte-enable handling, posted behavior, transaction-ID behavior, pool credit allocations, early wakeup enablement, common performance counters, A2S control fields, and tag allocation counters.
- RAS state includes central error-event/intr/link-disable controls, central status bits, leaf-level interrupt/stall/fatal/nonfatal/correctable controls, leaf status mirrors, and IOHUB RAS interrupt or virtual-wire indications.
- PCIe/RCC state includes endpoint/downstream bus controls, config controls, RX/TX/LTR and DPA fields, error control/status bits, link speed/control settings, requester IDs, bus number routing, peer memory ranges, GPUIOV/console IOV windows, host VM enablement, margining parameters, feature toggles, BACO/reset controls, and VDM support.
- BIF_BX1 system state includes indirect PCIe access windows, BIOS/SBIOS/driver/firmware scratch storage, GFX MMIO CAM mappings, interrupt control, doorbell controls and interrupts, FB enablement, VF resource enable/status bitmaps, ring-buffer base/read/write pointers, mailbox selection, pad controls, save/restore scratch state, and S5 memory power state.
- PF1 state includes self-ring doorbell aperture base/control, BME and atomic error logging, HDP coherency flush/invalidate trigger addresses, and per-engine GPU HDP flush request bits visible at the end of the chunk.

Many fields are bitmaps or repeated arrays: virtual-wire sets 0-9, RAS leaves 0-3, DPA power allocation entries 0-7, peer windows 0-3, BIOS/SBIOS/driver/FW scratch registers 0-15, CAM entries 0-7, VF bitmaps up to VF30/VF31 depending on field family, and HDP flush engines CP0-CP9/SDMA0-SDMA1 plus reserved engine bits.

## Dependencies

Direct dependencies are preprocessor-level:

- The companion offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h` supplies `reg*`, `mm*`, or `smn*` register addresses and base-index macros for the fields described here.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` directly includes this header and the matching offset header for NBIF 6.3.1 device support.
- AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, `RREG32_SOC15`, `WREG32_PCIE`, `RREG32_PCIE`, and `SOC15_REG_OFFSET` depend on exact macro spelling for token-pasted field and register names.
- Similar NBIO implementations, especially `nbio_v7_11.c`, show how visible families like `BIF_BX1_BIF_FB_EN`, `BIF_BX1_INTERRUPT_CNTL`, `BIF_BX_PF1_DOORBELL_SELFRING_GPA_APER_*`, `BIF_BX_PF1_GPU_HDP_FLUSH_REQ`, and `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` are used in runtime code.
- RAS handling in related code reads `BIFL_RAS_CENTRAL_STATUS`, extracts `BIFL_RasContller_Intr_Recv`, writes status back to clear latched conditions, and sends interrupt EOI through separate IOHC registers.

Visible address-block transitions:

- `nbif_bif_ras_bif_ras_regblk` begins at line 20650.
- `nbif_rcc_dwn_dev0_BIFDEC1` begins at line 20885.
- `nbif_rcc_dwnp_dev0_BIFDEC1` begins at line 20938.
- `nbif_rcc_ep_dev0_BIFDEC1` begins at line 20987.
- `nbif_rcc_dev0_BIFDEC1` begins at line 21214.
- `nbif_bif_bx_SYSDEC` begins at line 21505.
- `nbif_bif_bx_pf_SYSPFVFDEC` begins at line 21781.
- `nbif_bif_bx_BIFDEC1` begins at line 21801.
- `nbif_bif_bx_pf_BIFPFVFDEC1` begins at line 22542.

## Risks and Edge Cases

- The first visible lines are a partial `BIF_PASID_ERR_CLR` group. `PASID_ERR_CLR_DEV0_F0__SHIFT` and the register comment are in the previous chunk, while the masks for F0-F6 are visible here.
- The last visible register, `BIF_BX_PF1_GPU_HDP_FLUSH_REQ`, is incomplete. The chunk includes shifts for CP0-CP9, SDMA0-SDMA1, and RSVD_ENG0-RSVD_ENG5 only; later reserved-engine shifts and all masks continue after line 22608.
- Numeric full-width masks such as `0xFFFFFFFFL` appear for data/scratch/address fields. They describe layout, not access safety; write semantics still depend on the hardware register contract.
- Several status registers are likely write-one-to-clear or write-back-to-clear in downstream code, especially RAS central/leaf status and error log/status registers. Incorrect use can lose diagnostics or fail to acknowledge hardware interrupts.
- Doorbell, HDP flush, FB enable, reset, BACO, IOV, and VF enable/status fields directly affect memory visibility, interrupt delivery, virtualization isolation, and power-state transitions when used by runtime code.
- Repeated bitmaps and arrays are prone to off-by-one or copy/paste mistakes in consumers: VF enable/status macros omit or include different top VF indices by register family, and HDP flush request/done bitmaps must line up with engine IDs.
- Register names ending in generic words like `STATUS`, `CNTL`, `DATA`, `ADDR`, or `MASK` must not be normalized or renamed; generated helper macros rely on exact token spelling.
- Manual edits are high risk because this is a generated hardware header. Numeric equality is not enough if macro names change, since in-tree helpers token-paste register and field identifiers.

## Unresolved Cross-Chunk References

- The beginning of `BIF_PASID_ERR_CLR`, including its comment and `PASID_ERR_CLR_DEV0_F0__SHIFT`, is before line 20134.
- The preceding PASID error log and atomic/DMA error log context is outside this chunk, so the relationship between PASID status and clear fields must be merged from the previous chunk.
- The complete `BIF_BX_PF1_GPU_HDP_FLUSH_REQ` field list continues after line 22608, including additional reserved engine shifts and the matching masks.
- The corresponding `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` register appears after this chunk and is needed to understand request/done handshakes used by HDP flush code.
- Register offsets, base indices, defaults, reset values, and access type metadata are not present in this `*_sh_mask.h` slice; they must be resolved from companion generated NBIF 6.3.1 headers or the hardware register database.
- Runtime semantics for virtual-wire voltage-change handshakes, RAS clearing, RCC PCIe link/error handling, GPUIOV/VF isolation, BACO transitions, ring-buffer operation, pad controls, and HDP coherency flushes are implemented in other AMDGPU/NBIO code and cannot be proven from this macro-only chunk alone.
