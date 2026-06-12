# Chunk Research: chunk_1918dd239f56_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 98567-101016

## Scope

This chunk is a generated NBIO 2.3 shift/mask header slice. It contains C preprocessor constants for bitfield positions and masks in PCIe/NBIO configuration registers. There are no functions, structs, enums, inline helpers, or executable statements in the requested range.

The range starts at the final mask line for `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_27`, continues through complete `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_28` through `_63` definitions, then enters the `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` address block. Within that block family it covers complete PCI configuration field definitions for `BIF_CFG_DEV0_EPF0_VF0_1`, `VF1_1`, and `VF2_1`, and the beginning of `VF3_1` through the first two visible `DEVICE_CNTL` mask lines. The chunk ends in the middle of the `BIF_CFG_DEV0_EPF0_VF3_1_DEVICE_CNTL` field list.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,135 visible `#define` directives: 1,072 shift constants and 1,063 mask constants. The mismatch is expected because the requested range starts and ends in the middle of generated register field groups.
- TPH steering table fields use the repeated shape `TPH_ST_LOWER_ENTRY` at shift `0x0` with mask `0x00FFL` and `TPH_ST_UPPER_ENTRY` at shift `0x8` with mask `0xFF00L`.
- Each complete virtual-function block (`VF0`, `VF1`, `VF2`) exposes 79 register comments worth of field definitions. The visible partial `VF3` block exposes the first 30 register groups and is incomplete at the end boundary.
- The virtual-function blocks describe PCI conventional header fields: vendor/device ID, command, status, revision/class code fields, cache line, latency, header, BIST, six BARs, CardBus CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, and min/max latency.
- PCI Express capability definitions cover `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capability definitions cover MSI and MSI-X: message control, addresses/data, mask and pending bits, MSI-X table and PBA BIR/offset fields.
- Vendor-specific and AER definitions cover enhanced capability list headers, vendor-specific header/data registers, uncorrectable error status/mask/severity fields, correctable error status/mask fields, advanced error capability/control, header logs, and TLP prefix logs.
- ATS and ARI definitions cover enhanced capability headers, ATS invalidate queue and enable fields, and ARI function-group capability/control fields.

## Control Flow

There is no runtime control flow in this chunk. The constants participate in control flow only when included by C files that read, write, or update NBIO/PCIe registers.

The typical consumer pattern is:

1. Include `nbio_2_3_offset.h` to get a register address such as `cfgBIF_CFG_DEV0_EPF0_VF0_1_DEVICE_CNTL`.
2. Include this `nbio_2_3_sh_mask.h` header to get field masks and shifts such as `BIF_CFG_DEV0_EPF0_VF0_1_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK` and `...__SHIFT`.
3. Read a register value, extract a field with `(value & FIELD_MASK) >> FIELD__SHIFT`, or prepare an update by clearing `FIELD_MASK` and ORing a shifted value.
4. Execute the actual MMIO/config-space access through NBIO, SMN, PCIe, or AMDGPU register helpers outside this header.

Incorrect field metadata can therefore alter driver control decisions indirectly, for example by reporting the wrong PCIe link width/speed, enabling or disabling the wrong PCIe control bit, masking the wrong AER error, or programming an ATS/ARI control field incorrectly.

## State And Data Effects

- This chunk has no mutable state and performs no reads or writes by itself.
- Its constants describe bit layout for hardware state in NBIO PCIe configuration-space registers.
- Hardware state reachable through consumers includes TPH steering entries, PCI command/status bits, BAR and ROM decode fields, MSI/MSI-X interrupt configuration, PCIe device/link capability and control state, AER status/mask/severity logging, ATS translation/cache controls, and ARI function-group controls.
- The `VF0`, `VF1`, and `VF2` groups are structurally repeated. In the matching offset header their vendor-ID addresses are spaced by `0x1000` (`0xfffe10300000`, `0xfffe10301000`, `0xfffe10302000`), with the partial `VF3` group beginning at `0xfffe10303000`.
- Many status and error fields correspond to PCI/PCIe-defined semantics, but this chunk does not encode access rules such as read-only, write-one-to-clear, reset values, or side effects. Those rules must be inferred from hardware documentation, default headers, or consuming code.

## Dependencies

- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; it provides the register addresses that pair with these field masks and shifts.
- The matching reset/default dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`; it provides generated default values for many of the same register names.
- Direct includes of this header are visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- Runtime register access depends on AMDGPU/NBIO helper macros and functions outside this chunk, such as generated register address macros, `RREG32`/`WREG32`-style MMIO helpers, SMN accessors, and PCIe configuration access paths.
- Field names mirror standard PCI/PCIe capability structures, so semantic interpretation also depends on the PCI Express specification and AMD NBIO register database, neither of which is present in this source slice.

## Risks And Invariants

- The central invariant is exact bitfield fidelity. A wrong mask or shift compiles cleanly but makes every consumer read or write the wrong bits.
- The requested range begins mid-register at line 98567. The surrounding lines 98563-98566 contain the comment and first three definitions for `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_27`; this chunk only contains that register's `TPH_ST_UPPER_ENTRY_MASK`.
- The requested range ends mid-register at line 101016. The remaining `BIF_CFG_DEV0_EPF0_VF3_1_DEVICE_CNTL` masks, beginning with `FATAL_ERR_EN_MASK`, are outside this chunk.
- Generated naming is part of the API. Token-pasting or direct macro consumers require exact register prefixes (`BIF_CFG_DEV0_EPF0_VF<n>_1`) and exact field suffixes (`__SHIFT`, `_MASK`).
- Repeated VF blocks must remain structurally aligned. Copying a field from one VF instance to another with the wrong instance prefix can compile while targeting the wrong virtual function.
- Mask widths must match the target register width. This chunk mixes 8-bit, 16-bit, and 32-bit fields, including full-width `0xFFFFFFFFL` masks for BARs, log registers, and address/data fields.
- Some reserved fields are intentionally represented, such as `DEVICE_STATUS2__RESERVED`. Validators should not treat all reserved names as dead or removable.
- Manual edits are high risk because this is a generated ASIC contract. Regeneration from the authoritative register database is safer than local hand changes unless a hardware erratum explicitly requires a patch.

## Unresolved Cross-Chunk References

- Lines before 98567 are needed to complete `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_27` and to see the earlier `EPF3_1` TPH tables `0` through `26`.
- Lines after 101016 are needed to complete `BIF_CFG_DEV0_EPF0_VF3_1_DEVICE_CNTL`, the rest of the `VF3` PCIe capability block, and any following VF/register groups.
- Address constants for every visible register are outside this file slice in `nbio_2_3_offset.h`; this chunk only supplies field layout.
- Reset/default values are outside this file slice in `nbio_2_3_default.h`; access permissions and side effects are not encoded here.
- The actual runtime paths that consume these fields are outside the chunk in NBIO, MxGPU/SR-IOV, and SMU power-management code. This report cannot prove which of the visible VF/TPH/AER/ATS/ARI fields are exercised on a given ASIC path.
