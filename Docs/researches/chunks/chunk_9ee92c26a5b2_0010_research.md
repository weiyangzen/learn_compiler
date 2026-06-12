# Chunk Research: chunk_9ee92c26a5b2_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 22078-24535

## Scope

This chunk is a generated-style AMD NBIO 7.4 register shift/mask header segment. It provides C preprocessor constants for bitfield extraction and construction, not executable functions or data objects. The public API exposed by this chunk is the macro namespace itself: every `*_SHIFT` macro gives the field lsb, and every `*_MASK` macro gives the field mask for the named hardware register field.

The chunk begins inside `GDCSOC_RAS_LEAF5_STATUS` and ends inside `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1`, so both boundary registers are only partially visible here.

## APIs And Register Groups

### RAS Status

The first visible definitions finish `GDCSOC_RAS_LEAF5_STATUS` and fully define `GDCSOC_RAS_LEAF6_STATUS` plus `GDCSHUB_RAS_CENTRAL_STATUS`. These fields describe RAS error/egress state such as error event reception, poison and parity detection, generated/propagated error-event state, and central hub L2C/C2L egress-stall/error-event detection. Consumers use these macros to test sticky or live hardware status bits after reading the matching register addresses from the sibling address header.

### `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`

Most of the chunk defines `BIF_CFG_DEV0_SWDS0_*` PCI/PCIe configuration-space fields for device 0 SWDS0. It covers conventional PCI header fields such as vendor/device ID, command/status, revision/class, cache line, latency, header/BIST, BAR/base and bridge windows, interrupt line/pin, bridge control, and power-management capability/status fields.

The same address block then defines PCI Express capability fields:

- PCIe capability header, device capability/control/status, link capability/control/status, slot capability/control/status, and their version 2 counterparts.
- MSI and SSID capability fields.
- Vendor-specific, VC, device serial number, AER, secondary PCIe, ACS, DLF, 16GT PHY, and margining enhanced capability fields.
- Per-lane repeated fields for lanes 0-15, including equalization controls, 16GT equalization controls, and margining control/status.

The AER fields include uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs. The lane repeated groups share identical layouts and differ only by lane number in the macro name.

### RCC Strap, Endpoint, Downstream, Downstream-Port, Shadow, And Misc Blocks

The chunk also defines register field macros for several RCC-related address blocks:

- `nbio_nbif0_rcc_strap_BIFDEC1`: `RCC_STRAP0_RCC_DEV0_EPF0_STRAP0` device ID, revision ID, function enable, legacy type, and D1/D2 support strap fields.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1` and `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`: endpoint-side PCIe control/status fields for two similarly shaped dev0 instances, including scratch, error reporting, interrupt enable/status, hidden-register decode enables, LTR control, DPA capability/control/power allocation, PME control, requester ID, RX/TX controls, error control, and link speed straps.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` and `nbio_nbif0_rcc_dwn_dev0_RCCPORTDEC`: downstream-side scratch/control/config/RX/bus/cfg fields, including hardware-init write lock, UR/LTR behavior, immediate PMI disable, AER completion timeout relaxed-ordering disable, and hidden-register decode enables.
- `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1` and `nbio_nbif0_rcc_dwnp_dev0_RCCPORTDEC`: downstream-port error control, RX error ignore controls, link-speed strap fields, link-bandwidth-notification disable, and LTR message info.
- `nbio_nbif0_rcc_shadow_reg_shadowdec`: shadow PCI configuration fields for command, BARs, bridge windows, IRQ bridge control, and SUC index/data.
- `nbio_nbif0_rcc_strap_rcc_strap_internal`: `RCC_STRAP1_RCC_DEV0_EPF0_STRAP0`, mirroring the `RCC_STRAP0` field layout.
- `nbio_nbif0_bif_misc_bif_misc_regblk`: scratch, interrupt polarity/enable, outstanding VC allocation, `BIFC_MISC_CTRL0`, `BIFC_MISC_CTRL1`, BME error logs, RCC/BIH BME error logs, and the beginning of DMA attribute override fields for dev0 functions 0 and 1.

## Control Flow

There is no runtime control flow in this chunk. Include-time behavior is limited to preprocessor symbol definition. At runtime, driver control flow elsewhere typically reads or writes NBIO registers, applies these masks, and shifts by the corresponding `*_SHIFT` value to test, clear, or program individual hardware fields.

The only implied operational ordering comes from the hardware domains represented by the macros: status fields are read and sometimes cleared by paired clear fields, capability fields are read to advertise hardware features, control fields are written during initialization or link/power/error setup, and strap/shadow fields influence configuration-space exposure.

## State Model

The state represented here is entirely hardware register state:

- PCI/PCIe configuration identity and capability state: IDs, class codes, BARs, bridge windows, MSI, PM, PCIe link/device/slot capabilities, VC, ACS, AER, DLF, 16GT PHY, and margining.
- PCIe link training and diagnostics: negotiated speed/width, equalization phases, lane presets, parity/mismatch status, lane margining commands/status, and link bandwidth notifications.
- Error reporting and masking state: RAS leaf status, AER correctable/uncorrectable status/mask/severity, endpoint/downstream error-reporting disables, RX ignore controls, completion timeout disables, poison/access-violation reporting, and BME-low logs.
- Power-management and latency state: PM/PME controls, DPA substates and power allocation, LTR controls, D-state bypass, and immediate PMI behavior.
- Internal routing/ordering/attribute state: outstanding VC allocation, DMA/HST/GSI arbitration or chain controls, relaxed-ordering/no-snoop/IDO/SNR overrides, requester IDs, and hidden-register decode enables.

Several fields with names containing `CLEAR_` are write-side controls for clearing latched BME-low status bits. The matching non-clear fields are status bits. Code using those pairs must preserve the distinction between observed status and write-to-clear controls.

## Dependencies

This header fragment depends on C preprocessor inclusion by AMDGPU/NBIO driver code and on companion generated headers that provide register addresses or indices for the same register names. The macros alone do not name MMIO offsets. Practical consumers need a register access layer, usually AMDGPU register read/write helpers, plus address macros from files adjacent to `nbio_7_4_sh_mask.h`.

The field names encode hardware blocks and PCIe specification concepts. Correct use depends on matching these masks to the exact NBIO 7.4 register layout; using them against a different ASIC revision or a different NBIO IP version would decode or program the wrong bits.

## Risks

- Because this is a generated register header, manual edits are high risk. A wrong mask or shift can silently corrupt hardware programming, error handling, or advertised PCIe capability state.
- The macro names are long and mechanically similar; copy/paste mistakes between lane numbers, dev0 instance suffixes (`_0` versus `_1`), or function numbers are easy to miss in review.
- Some field names include repeated words such as `*_MASK_MASK` where the field name itself ends in `MASK`; this is expected for generated constants but can confuse manual searches or downstream code generation.
- The chunk includes reserved fields and full-register masks. Treating reserved fields as generally writable could conflict with hardware requirements.
- BME error log clear bits occupy high bits while status bits occupy low bits. Read/modify/write code must avoid accidentally writing clear bits when only inspecting status.
- The line range cuts through two registers, so a consumer reading only this chunk would miss the first `GDCSOC_RAS_LEAF5_STATUS` shift definitions and the final `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1` masks.

## Unresolved Cross-Chunk References

- Lines before 22078 define the start of `GDCSOC_RAS_LEAF5_STATUS`, including `ERR_EVENT_RECV`, `POISON_ERR_DET`, `PARITY_ERR_DET`, and `ERR_EVENT_GENN_STAT` shift macros. This chunk only contains the later shifts and all visible masks for that register.
- Lines after 24535 finish `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1`, including the remaining dev0 function 1 masks for RO, SNR, and non-IDO block-level fields, and then continue with the analogous DMA attribute override registers for later functions.
- Register-address definitions for every register named here are outside this `_sh_mask.h` file or in another part of the generated header set. This chunk cannot identify MMIO offsets by itself.
- Runtime users that interpret these fields, especially NBIO initialization, PCIe link setup, RAS/AER handling, and SR-IOV/virtual-function setup code, are outside this chunk.
