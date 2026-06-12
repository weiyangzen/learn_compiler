# Chunk Research: chunk_0069ba1a1fd3_0050

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 118434-120861

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register bitfield mask header slice. It contains C preprocessor constants only: register-field `__SHIFT` values and raw `_MASK` values grouped by generated `//<register>` comments and `// addressBlock:` boundaries. There are no functions, structs, enums, variables, branches, loops, or direct register accesses in this range.

The slice contains 2,428 source lines with 2,161 `#define` lines: 1,083 shift constants and 1,078 mask constants. It starts immediately after the preceding `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC` register group, begins its own visible content at `RCC_DEV0_2_RCC_BUSNUM_CNTL1`, crosses several NBIO address blocks, and ends after `BIFPLR0_2_PCIE_CORR_ERR_STATUS`; the next register, `BIFPLR0_2_PCIE_CORR_ERR_MASK`, starts outside this range.

Visible address blocks are:

- `nbio_nbif0_bif_bx_BIFDEC1`, covering the `BIF_BX2_*` BIF control, interrupt, doorbell, VF, BACO, LUT, remap, ring-buffer, mailbox, and pad-control surface.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, covering `BIF_BX_PF2_*` PF/VF BME, atomic error, self-ring doorbell, HDP coherency flush/invalidate, GPU HDP flush request/done, mailbox, and VM hypervisor mailbox registers.
- `nbio_nbif0_gdc_GDCDEC`, covering `GDC1_*` SDP/power-gating controls and doorbell range/status registers.
- `nbio_nbif0_rcc_dev0_epf0_BIFDEC2`, covering `RCC_DEV0_EPF0_1_GFXMSIX_*` MSI-X vector table and pending bit array fields.
- `nbio_iohub_nb_nbcfg_nb_cfgdec`, covering early `NB_NBCFG1_*` northbridge PCI config identity, command/status, adapter ID, and scratch fields.
- `nbio_pcie0_bifplr0_cfgdecp`, covering `BIFPLR0_2_*` PCI/PCIe bridge configuration, PM, MSI, vendor-specific, virtual-channel, serial-number, and AER fields through correctable error status.

## APIs And Macro Surface

The exported API surface is a flat macro namespace consumed through AMDGPU register access and bitfield helper macros:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted raw bit mask in the register value.
- `//<REGISTER>` comments identify the register group for subsequent field constants but do not define symbols.
- `// addressBlock:` comments identify generated hardware address-block boundaries but do not define symbols.

The opening visible `RCC_DEV0_2` and `RCC_DEV0_3` groups describe requestor/control-complex fields for bus number lists, captured host bus numbers, peer framebuffer offsets, dev/function-number lists, link entry/exit bits, common link PME/LTR controls, endpoint requester ID restore, low-switch LTR latency, and MH arbitration policy.

The `BIF_BX2_*` block defines fields for BIF MM indirect access disable/write-protect control, bus coherency and HDP flush behavior, scratch registers, reset controls, interrupt generation/dummy-read/nonsnoop behavior, clock request pad controls, feature gating, doorbell controls and interrupt controls, framebuffer read/write enable, transaction-pending status, BACO entry/exit timing, memory type, GFX address LUT entries 0-15, VF register-write/doorbell/framebuffer enable and status bitmaps, remapped HDP flush controls, BIF ring-buffer base/read/write pointers, mailbox indexing, GPU IOV configuration sizes, and pad control bits.

The `BIF_BX_PF2_*` block defines PF/VF-facing fields for bus-master-enable status, atomic-operation error logs, self-ring doorbell aperture base/control, HDP register and memory coherency flush/invalidate controls, large per-client GPU HDP flush request/done bitmaps, pending transaction status, GFX address LUT bypass, mailbox transfer/receive dwords, mailbox control/interrupt bits, and a VMHV mailbox payload.

The `GDC1_*` block defines SDP port and SOCCLK controls, MGCG controls, doorbell status, doorbell ranges for SDMA, IH, VCN, RLC, CSDMA, ATDMA controls, doorbell fence controls, S2A miscellaneous controls, and NGDC wakeup/power-gating master/slave controls.

The `RCC_DEV0_EPF0_1_GFXMSIX_*` block exposes MSI-X table fields for vectors 0-3: low/high message address dwords, message data, per-vector mask, and pending-bit array state.

The `NB_NBCFG1_*` block exposes PCI config identity and command/status fields for the northbridge config space: vendor/device IDs, I/O and memory enable, bus-master enable, parity/SERR behavior, capability-list status, devsel timing, error-status bits, revision/cache/latency/header fields, adapter IDs, and a scratch register.

The `BIFPLR0_2_*` block defines a PCI bridge/root-port style config and capability surface: vendor/device ID, command/status, revision and class code, header/BIST, secondary/subordinate bus numbering, I/O and memory base/limit windows, prefetchable windows, capability pointers, interrupt line/pin, bridge control, PMI capability/status-control, PCIe device/link/slot/root capability-control-status registers, Device/Link/Slot 2 registers, MSI capability/address/data, SSID and MSI mapping, vendor-specific enhanced capability, virtual-channel capability/control/status and VC0/VC1 resources, device serial number dwords, and Advanced Error Reporting uncorrectable status/mask/severity plus correctable error status.

## Control Flow

There is no runtime control flow in this chunk. The only operational pattern is compile-time macro substitution. External code reads or writes an NBIO register, uses a `_MASK` macro to preserve or isolate bits, and uses a matching `__SHIFT` macro to pack or unpack field values.

A typical consuming flow is:

1. An NBIO implementation includes `nbio_7_7_0_offset.h` and this `nbio_7_7_0_sh_mask.h` header.
2. Code obtains the register address from a matching `reg<REGISTER>` offset macro.
3. It reads the register through helpers such as `RREG32_SOC15`, `RREG32_PCIE_PORT`, or related NBIO/PCIe accessors.
4. It updates fields through `REG_SET_FIELD`, `REG_GET_FIELD`, explicit mask/shift operations, or direct ORing of one-bit masks.
5. It writes the resulting value back through `WREG32_SOC15`, `WREG32_PCIE_PORT`, or equivalent helpers.

The header therefore affects runtime behavior indirectly. Incorrect masks or shifts can redirect a caller's intent to the wrong bitfield while leaving the C code syntactically valid.

## State And Data Semantics

This chunk owns no mutable software state. The state described by these constants lives in NBIO hardware registers and PCI/PCIe configuration spaces.

Important state domains visible here include:

- PCI requester/routing state: host bus capture, bus-number matching, dev/function ID lists, peer framebuffer offsets, requester ID restore, and bridge aperture/base-limit fields.
- Link and power-management state: link-down entry/exit, PME blocking, LTR timers, clock request pad controls, BACO exit timers, NGDC power-gating controls, and PMI status/control fields.
- Doorbell and interrupt state: BIF doorbell controls, per-engine GDC doorbell ranges, interrupt dummy-read/nonsnoop behavior, MSI-X vector address/data/mask fields, MSI capability fields, and bridge interrupt line/pin fields.
- Memory and coherency state: framebuffer read/write enables, VGA/MM coherency disable fields, HDP flush and invalidate controls, remap flush controls, self-ring doorbell aperture base/control, memory type, and address LUT programming.
- Virtualization and GPU IOV state: VF register-write, doorbell, and framebuffer enable/status bitmaps; PF/VF transaction-pending flags; GPU IOV configuration sizes; VMHV mailbox fields.
- PCIe capability and error-reporting state: device/link/slot/root capabilities and status, virtual channels, serial-number capability, AER uncorrectable status/mask/severity, and correctable error status.

The macros do not encode access type, reset value, sticky/write-one-to-clear behavior, reserved-bit rules, legal enum values, or required programming order. Those semantics must be resolved from hardware documentation, generated default headers, address headers, and runtime call sites.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this header together with `nbio_7_7_0_offset.h` and uses the generated masks/shifts through AMDGPU register helpers.
- The matching address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`; it supplies `reg<REGISTER>` address constants and base indexes for the register names whose fields are defined here.
- Generic AMDGPU bitfield helpers such as `REG_SET_FIELD` and `REG_GET_FIELD` depend on the exact `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` naming convention.
- Register IO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT` provide the runtime access paths; this header only describes field layout.
- Neighbor NBIO generated headers such as `nbio_7_2_0_sh_mask.h`, `nbio_7_11_0_sh_mask.h`, and `nbio_7_0_sh_mask.h` contain closely related register groups. Similarity is useful for comparison but does not make their constants interchangeable with NBIO 7.7.0.
- PCI/PCIe architectural definitions are external dependencies for interpreting command/status, bridge windows, PM, MSI/MSI-X, VC, AER, and link capability fields.

## Risks And Invariants

- The main invariant is exact generated register-map fidelity. A one-bit shift or mask error can silently alter link, interrupt, aperture, VF, doorbell, or error-reporting behavior.
- Macro names are part of the API. Token-pasting helpers require the exact register and field spelling; renaming a field or changing a prefix breaks consumers even if the numeric mask is unchanged.
- This chunk begins at a chunk boundary just after `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC`. Any validation that expects a register comment immediately before the first line must account for the previous register group being outside the requested range.
- The range ends at `BIFPLR0_2_PCIE_CORR_ERR_STATUS`; the corresponding correctable error mask/control groups continue outside the chunk. Local analysis cannot claim the AER correctable-error surface is complete.
- The same conceptual registers repeat across BIF instances and device/function prefixes. Combining `BIF_BX2`, `BIF_BX_PF2`, `GDC1`, `RCC_DEV0_EPF0_1`, or `BIFPLR0_2` masks with a different instance's address macro can compile but program the wrong hardware.
- Large VF and HDP flush bitmaps are especially copy/paste-sensitive because adjacent fields differ only by client number or block abbreviation.
- PCI bridge aperture, bus-number, command, bus-master, and memory-enable fields affect routing and isolation. Incorrect programming can expose the wrong address ranges or break enumeration.
- Doorbell and interrupt fields can lose events or create interrupt storms if masks and enable bits are confused.
- AER status, mask, and severity registers have parallel field names. Error-handling code must not confuse a status-clearing field with a mask or severity field.
- Reserved bits are not documented in this header. Consumers must preserve them unless the hardware contract states otherwise.

## Unresolved Cross-Chunk References

- Previous chunk: the preceding `RCC_DEV0_3_RCC_FEATURES_CONTROL_MISC` register group begins before line 118434 and its final mask line directly precedes this chunk. Full RCC DEV0_3 feature semantics require that earlier range.
- Earlier chunks define related `RCC_DEV0_2`, `RCC_DEV0_3`, lower BIF/GDC instances, and possibly the matching `BIF_BX0`, `BIF_BX1`, `BIF_BX_PF0`, `BIF_BX_PF1`, and `GDC0` groups used by visible AMDGPU NBIO 7.7 call sites.
- Next chunk: `BIFPLR0_2_PCIE_CORR_ERR_MASK` starts immediately after this range, followed by later AER and PCIe capability fields. The correctable-error handling surface is incomplete in this chunk.
- Register offsets and base indexes are outside this mask header slice and must be resolved in `nbio_7_7_0_offset.h`.
- Runtime sequencing for doorbell setup, HDP flush/invalidate, BACO/power-gating transitions, MSI/MSI-X programming, VF enable/status management, PCIe link configuration, bridge-window setup, and AER handling must be resolved in AMDGPU NBIO/PCIe code and hardware documentation.
- Access modes, reset values, default values, and legal field values are not visible here; generated default headers and ASIC register specifications are needed to validate those properties.
