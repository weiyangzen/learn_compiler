# Chunk Research: chunk_23b03d65ea77_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 36649-39075

## Scope

This chunk is a generated-style AMD NBIO 7.0 register field header slice. It contains preprocessor constants only: 2,150 `#define` entries, split evenly between 1,075 `__SHIFT` macros and 1,075 `_MASK` macros. There are no functions, structs, enums, inline helpers, runtime branches, include directives, or include-guard boundaries in this range.

The API surface is the exported macro naming convention used by AMDGPU register helpers: `REGISTER__FIELD__SHIFT` gives a field low-bit position and `REGISTER__FIELD_MASK` gives the bit mask. Consumers combine these field layouts with matching register addresses from the NBIO 7.0 offset/default/SMN headers and with helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and direct mask/shift operations.

## APIs And Register Macro Surface

The chunk begins in the middle of the `nbio_nbif0_rcc_pfc_usb3_0_RCCPFCDEC` block, exposing only the final two masks for `RCC_PFC_USB3_0_RCC_PFC_PME_RESTORE`, then completes the remaining USB3_0 PFC restore fields:

- `RCC_PFC_USB3_0_RCC_PFC_STICKY_RESTORE_0` status bits for poison, completion timeout/abort, unexpected completion, malformed TLP, ECRC, unsupported request, and advisory non-fatal errors.
- `RCC_PFC_USB3_0_RCC_PFC_STICKY_RESTORE_1` through `5`, full-width captured TLP header and TLP prefix restore fields.
- `RCC_PFC_USB3_0_RCC_PFC_AUXPWR_CNTL`, auxiliary current and auxiliary power-detected override fields.

It then defines repeated RCC PFC endpoint register sets for these address blocks:

- `nbio_nbif0_rcc_pfc_usb3_1_RCCPFCDEC`
- `nbio_nbif0_rcc_pfc_acp_RCCPFCDEC`
- `nbio_nbif0_rcc_pfc_az_RCCPFCDEC`
- `nbio_nbif0_rcc_pfc_mp2_RCCPFCDEC`
- `nbio_nbif0_rcc_pfc_sata_RCCPFCDEC`
- `nbio_nbif0_rcc_pfc_gbe0_RCCPFCDEC`
- `nbio_nbif0_rcc_pfc_gbe1_RCCPFCDEC`

For each complete PFC endpoint instance, the visible API pattern is:

- `*_RCC_PFC_LTR_CNTL`: snoop and non-snoop latency value/scale/requirement fields.
- `*_RCC_PFC_PME_RESTORE`: PME enable and PME status restore fields.
- `*_RCC_PFC_STICKY_RESTORE_0`: restored PCIe error status bits.
- `*_RCC_PFC_STICKY_RESTORE_1` through `5`: full-width TLP header dwords and TLP prefix restore fields.
- `*_RCC_PFC_AUXPWR_CNTL`: auxiliary current and power-detected override fields.

The chunk next covers `nbio_nbif0_bif_rst_bif_rst_regblk`, exporting reset and interrupt-control fields:

- Global reset controls: `HARD_RST_CTRL`, `RSMU_SOFT_RST_CTRL`, `SELF_SOFT_RST`, `BIF_GFX_DRV_VPU_RST`, and `BIF_RST_MISC_CTRL` through `3`.
- Function-level reset controls for device 0 and device 1 physical functions: `DEV0_PF0_FLR_RST_CTRL` through `DEV0_PF7_FLR_RST_CTRL`, matching `DEV1_PF0_FLR_RST_CTRL` through `DEV1_PF7_FLR_RST_CTRL`, plus per-PF D3hot-to-D0 reset controls.
- Reset and power interrupt status/mask families: `BIF_INST_RESET_INTR_STS`, `BIF_PF_FLR_INTR_STS`, `BIF_D3HOTD0_INTR_STS`, `BIF_POWER_INTR_STS`, `BIF_PF_DSTATE_INTR_STS`, and their corresponding `*_MASK` registers.
- Power-state latch/control fields: `BIF_PF_FLR_RST`, `BIF_DEV0_PF*_DSTATE_VALUE`, `BIF_DEV1_PF*_DSTATE_VALUE`, and `BIF_PORT0_DSTATE_VALUE`/`BIF_PORT1_DSTATE_VALUE`.

The RAS block `nbio_nbif0_bif_ras_bif_ras_regblk` defines:

- `BIF_RAS_LEAF0_CTRL`, `BIF_RAS_LEAF1_CTRL`, and `BIF_RAS_LEAF2_CTRL`, with poison/parity detection enable, error-event enable, and stall enable bits.
- `BIF_RAS_MISC_CTRL`, with fields for NBIF fatal/non-fatal error reporting enables, parity handling, and interrupt-vector selection.
- `BIF_IOHUB_RAS_IH_CNTL`, with interrupt ring/vector controls and timeout fields.
- `BIF_RAS_VWR_FROM_IOHUB`, a virtual wire indication field.

The final large section starts the PCI configuration endpoint-function block `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, using the macro prefix `BIF_CFG_DEV0_EPF0_2_*`. Visible field definitions include:

- Standard PCI config identity and command/status fields: vendor ID, device ID, command, status, revision, programming interface, class/subclass/base class, cache line, latency, header type, BIST, BAR1-BAR6 base address registers, adapter ID, ROM base, capability pointer, interrupt line/pin, and min/max latency.
- Vendor, power-management, PCIe, MSI, MSI-X, virtual-channel, and device-serial-number capability headers and payload fields.
- PCIe device/link capability, control, and status families: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and the corresponding `*2` registers.
- MSI/MSI-X message control, address/data, mask, pending, table, and PBA fields.
- Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, header logs, TLP prefix logs.
- BAR enhanced capability fields through the beginning of `BIF_CFG_DEV0_EPF0_2_PCIE_BAR4_CNTL`.

## Control Flow

There is no executable control flow in this chunk. The effective compile-time usage flow is:

1. NBIO 7.0 implementation files include this header with the corresponding offset/default/SMN headers.
2. Driver code reads or prepares a 16-bit or 32-bit register value.
3. It uses the exported field shift/mask macros, often through AMDGPU helper macros, to extract fields, set fields, preserve reserved bits, or construct register writes.
4. Hardware access occurs elsewhere through AMDGPU MMIO, PCI config, or SMN access paths.

The field names imply several hardware workflows, but this chunk does not implement them:

- RCC PFC endpoint restore logic preserves PME, LTR, sticky PCIe error, TLP header, and auxiliary-power state across power/reset events.
- BIF reset control logic covers hard reset, RSMU soft reset, self reset, graphics-driver/VPU reset, function-level reset, D3hot-to-D0 reset, interrupt status/masking, and D-state value reporting.
- BIF RAS controls enable or gate poison/parity detection, error-event forwarding, and interrupt routing.
- PCIe endpoint config fields encode normal PCI/PCIe capability discovery, command/status state, BAR sizing/control, MSI/MSI-X state, virtual-channel state, and AER status/mask/severity/logging state.

## State And Data Effects

The header itself has no mutable state and performs no reads or writes. Its constants describe mutable hardware and config-space state:

- PFC LTR fields represent snoop and non-snoop latency requirements. Incorrect masks or shifts can make a caller advertise the wrong latency tolerance.
- PFC PME restore fields represent wake-event enable/status restoration.
- PFC sticky restore fields preserve error status and captured TLP data. The `RESTORE_TLP_HDR_*` and `RESTORE_TLP_PREFIX` masks are full-width `0xFFFFFFFFL` fields.
- Reset-control fields represent destructive state transitions for hard, soft, self, function-level, D3hot-to-D0, and link-related reset flows.
- Interrupt status/mask fields represent edge/state reporting for instance reset, FLR, D3hot-to-D0, power, and PF D-state events.
- RAS fields represent poison/parity detection, error-event forwarding, stall behavior, RAS interrupt routing, and virtual-wire indication.
- PCI config fields represent standard device identity, memory BARs, command/status bits, capabilities, power-management state, PCIe link/device control, MSI/MSI-X routing, virtual channels, AER error state, header logs, and enhanced BAR controls.

The key invariant is numeric fidelity. These generated constants are hardware contract data; a one-bit error can compile cleanly while causing register writes, status decoding, interrupt masking, or config-space emulation to affect the wrong hardware bit.

## Dependencies

- Direct include sites visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` is the matching offset header for NBIO 7.0 register/config address constants. This chunk supplies field layouts only; absolute addresses are outside this file.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h` and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_smn.h` are sibling generated headers that provide reset/default and SMN-related NBIO data used with this mask header by NBIO 7.0 code.
- Common AMDGPU register helpers depend on the generated token spelling. Renaming `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` macros is an API break even if the numeric value is unchanged.
- Similar field families exist in other NBIO/NBIF generation headers, but bit positions and visible instances may differ. Cross-generation consumers should not assume that the NBIO 7.0 values here match `nbio_7_2_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, or older `nbif_*_sh_mask.h` files.

## Risks And Invariants

- This file is generated hardware metadata. Manual edits risk divergence from the authoritative register database and from the matching offset/default headers.
- Many fields are reset, FLR, D-state, power, or interrupt controls. A wrong mask can produce destructive reset behavior, lose interrupt reporting, or leave a function in the wrong power state.
- `BIF_RST_MISC_CTRL__DRV_RST_CFG_MASK_MASK` and many PCIe error mask fields contain repeated `MASK` text because the hardware field is itself named `*_MASK`. Parsers must not treat `_MASK_MASK` as malformed.
- High-bit masks such as `0x80000000L` appear in LTR and reset/status fields. Consumers should follow the existing unsigned register-helper conventions rather than relying on signed `long` behavior.
- Full-width TLP header/prefix fields should be treated as complete 32-bit payloads, not narrow bit flags.
- The repeated per-instance and per-PF families must stay aligned by instance number. Examples include USB3_1/ACP/AZ/MP2/SATA/GBE0/GBE1 PFC blocks, `DEV0_PF0` through `PF7`, `DEV1_PF0` through `PF7`, and BAR1 through BAR4 control/capability fields.
- PCI config and PCIe AER fields mirror externally defined PCIe layouts. Generated names that look redundant or verbose may map to standard config-space semantics and should be preserved for compatibility.

## Unresolved Cross-Chunk References

- Lines before 36649 contain the start of `nbio_nbif0_rcc_pfc_usb3_0_RCCPFCDEC`, including `RCC_PFC_USB3_0_RCC_PFC_LTR_CNTL` and the `RCC_PFC_USB3_0_RCC_PFC_PME_RESTORE` shift definitions. This chunk begins with only the two PME restore masks.
- Lines before this chunk also contain the preceding PFC endpoint families, including PSP PFC restore fields immediately before the USB3_0 block.
- Lines after 39075 complete `BIF_CFG_DEV0_EPF0_2_PCIE_BAR4_CNTL` with `BAR_SIZE__SHIFT` and the BAR4 masks, then continue BAR5/BAR6, power-budget, DPA, secondary PCIe, lane equalization, ACS, ATS, SR-IOV, PASID, and later endpoint config fields.
- The complete PCI config endpoint function cannot be understood from this chunk alone because this range starts after earlier NBIO config/address blocks and stops partway through the endpoint-function PCIe enhanced BAR capability sequence.
- Runtime programming policy for these fields is outside this chunk. This report infers intended usage from generated register names and local AMDGPU register-header conventions, not from executable code in the range.
