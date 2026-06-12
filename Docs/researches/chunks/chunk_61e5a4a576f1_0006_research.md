# Chunk Research: chunk_61e5a4a576f1_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`
Line range: 14592-14865

## Scope

This chunk is the closing segment of `nbio_7_0_default.h`. It contains preprocessor constants for NBIO 7.0 register reset/default values and the file-closing `#endif`. There are no C functions, structs, runtime branches, or executable statements in this range.

The first lines are a continuation of a PCIe endpoint/function register block that begins before line 14592. The remaining content is organized by generated `// addressBlock:` comments for NBIF/RCC/BIF/GDC/SYSHUB register domains.

## APIs and Exposed Definitions

The public surface is a collection of `#define` macros ending in `_DEFAULT`. Consumers include AMDGPU NBIO/PCIe code that needs symbolic reset/default register values paired with register address and bitfield headers.

Visible macro groups:

- PCIe endpoint/function defaults at lines 14592-14604, including DPA substate power allocations, PME control, endpoint PCIe TX/RX/error control, and link speed control defaults.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` at lines 14607-14614, defining downstream PCIe control, config, RX, bus, scratch, and reserved defaults.
- `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1` at lines 14617-14623, defining downstream-port PCIe error/RX/link/strap/LTR message defaults.
- `nbio_nbif0_rcc_dev0_BIFPFVFDEC1` at lines 14626-14631, defining RCC PF/VF-visible defaults for error log, doorbell aperture enable, config memory size, reserved config, and IOV function identifier.
- `nbio_nbif0_rcc_dev0_BIFDEC1` at lines 14634-14666, defining RCC reset, BACO, peer register ranges, bus/config aperture, XDMA, bus number capture/listing, peer FB offsets, link control, requester-ID restore, LTR, and arbitration defaults.
- `nbio_nbif0_bif_bx_pf_BIFDEC1` at lines 14669-14735, defining BIF/BX PF defaults for indirect access, bus control, scratch, reset, interrupts, pad control, doorbell/FB enablement, pending transaction status, BACO exit timers, VDDGFX ranges, global doorbell apertures, HDP flush remap registers, ring-buffer registers, mailbox index, GPUIOV config sizes, and pad controls.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1` at lines 14738-14759, defining PF/VF-visible BIF status, atomic error, doorbell self-ring aperture, HDP coherency flush, GPU HDP flush request/done, transaction pending, mailbox message buffers, mailbox control/interrupt, and VMHV mailbox defaults.
- `nbio_nbif0_gdc_GDCDEC` at lines 14762-14775, defining GDC/doorbell/ATDMA/S2A/power-gating defaults.
- `nbio_nbif0_rcc_dev0_BIFDEC2` at lines 14778-14791, defining GFX MSI-X vector address/data/control defaults and PBA default.
- `syshub_mmreg_ind_syshubind` at lines 14794-14863, defining indexed SYSHUB defaults for SOCCLK/SHUBCLK dynamic scaling controls, DMA QoS and client controls, host client controls, clock-gating, idle/timer/scratch/mask registers, and NIC400 function-modifier registers.

Notable non-zero defaults in this chunk include:

- PCIe error control defaults of `0x00000500` for endpoint/downstream-port error control.
- Endpoint PCIe RX control default `0x01000000`.
- Downstream PCIe bus control default `0x00000080`.
- RCC reset enable `0x00008000`, peer register ranges `0xffff0000`, and common link control `0x00400000`.
- BX reset enable `0x00010003`, CLKREQB pad control `0x000008e0`, busy delay counter `0x0000003f`, BACO exit timers from `0x00000100` through `0x00000500`, VDDGFX aperture lower/upper ranges, doorbell global aperture ranges, HDP flush remap values `0x0000385c` and `0x00003858`, GPUIOV config sizes `0x00000008`, and final pad controls.
- Doorbell self-ring aperture control `0x00000100`.
- GDC SDP port controls `0x0000000f` and ATDMA misc control `0x04040001`.
- MSI-X vector control defaults `0x00000001`, likely meaning vectors reset masked or disabled depending on the associated bit definitions in companion headers.
- SYSHUB QoS defaults `0x0000001e`, DMA client control defaults `0x20200000`, clock-gating control `0x00082000`, HP timer `0x00000100`, MGCG controls `0x00000080`, and scratch default `0x00000040`.

## Control Flow

There is no runtime control flow. The only control-like construct is the terminating preprocessor `#endif` at line 14865, closing a guard or conditional region opened earlier in the file.

Compilation behavior is controlled entirely by inclusion of this header and macro expansion in dependent C sources. Register programming order, conditional ASIC handling, and masking are implemented outside this chunk.

## State and Data Model

The state represented here is hardware reset/default state for NBIO 7.0 register blocks. Each macro maps a register symbol to a 32-bit default literal.

State domains visible in the chunk:

- PCIe endpoint/downstream link state, PME, LTR, DPA power allocation, error, TX, RX, and speed/link controls.
- RCC state for reset, BACO, peer apertures, XDMA, requester IDs, bus numbering, FB offsets, and multi-host arbitration.
- BIF/BX PF state for resets, interrupts, doorbells, frame-buffer aperture enablement, BACO timing, VDDGFX apertures, HDP flush remapping, ring-buffer/mailbox state, GPUIOV sizing, and pad controls.
- PF/VF-visible BIF state for mailbox payloads, coherency flush, transaction pending, and doorbell self-ring aperture.
- GDC state for SDP ports, doorbell ranges, ATDMA, S2A, and power-gating controls.
- RCC MSI-X table/PBA defaults for GFX interrupt vectors.
- SYSHUB indexed register state for dynamic scaling, QoS, client controls, clock gating, idle/timing, and NIC400 bus fabric function modifiers.

Most defaults are zero, which implies disabled, unconfigured, empty, or reset state for many features. Non-zero values encode hardware policy defaults and should not be inferred without matching bitfield definitions.

## Dependencies

This chunk depends on companion generated register headers for meaning:

- Address headers provide the register addresses corresponding to these `mm...` and `ix...` symbols.
- Shift/mask headers provide bit interpretation for non-zero default literals.
- Consumers in AMDGPU NBIO/BIF/PCIe initialization code decide which defaults are actually written, read back, compared, or ignored.
- The `addressBlock` comments are generator metadata and rely on the broader generated register database for exact address-space layout.

The `mm` prefix indicates memory-mapped register defaults, while the `ix` prefix in the SYSHUB section indicates indirect/indexed register defaults. Correct use requires access through the matching direct or indirect register access path.

## Risks and Edge Cases

- This header defines generic macro names such as `mmPCIE_ERR_CNTL_DEFAULT`, `mmPCIE_RX_CNTL_DEFAULT`, `mmBUS_CNTL_DEFAULT`, and `mmINTERRUPT_CNTL_DEFAULT`. If multiple ASIC default headers are included together without namespacing discipline, macro collisions or redefinition warnings are possible.
- The range starts mid-block, so the owning `addressBlock` for lines 14592-14604 is outside this chunk. A merged report must resolve that context before assigning those endpoint PCIe defaults to a specific generated block.
- Non-zero defaults are opaque without masks. Misreading values like MSI-X vector control `0x00000001`, SYSHUB client controls `0x20200000`, VDDGFX aperture bounds, and pad controls could cause incorrect behavioral conclusions.
- Some defaults describe aperture/range bounds, for example VDDGFX and doorbell aperture lower/upper values. Treating them as simple scalar feature flags would be wrong.
- Line 14865 closes the header guard or conditional opened outside this chunk. Removing or moving this line would affect the whole generated header, but this chunk alone does not show the matching opener.

## Unresolved Cross-Chunk References

- The initial PCIe endpoint/function block begins before line 14592; the previous chunk should identify its `addressBlock` and earlier defaults.
- The header guard or conditional opened before this range is closed by line 14865; earlier chunks should name the guard macro.
- Companion address and shift/mask headers are required to decode these default literals into fields.
- Runtime users of these macros are outside this chunk. Cross-file research is needed to identify whether AMDGPU initialization writes these defaults directly, uses them for reset validation, or only exposes them as generated constants.
