# Chunk Research: chunk_58f42a65dd25_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 34377-36840

## Scope

This chunk is a generated-style AMD NBIO 4.3.0 shift/mask header slice. It defines C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used to pack and decode PCI/PCIe configuration-space and NBIO register fields.

The requested range is data-only preprocessor content. It contains no functions, structs, enums, storage objects, conditionals, loops, calls, or direct MMIO operations. The range contains 2,133 `#define` lines and 325 comment markers. Most visible registers have both shift and mask definitions, but the chunk starts and ends mid-register: it begins in `PSWUSCFG0_SUB_BUS_NUMBER_LATENCY` after several earlier shift definitions, and ends in the shift portion of `BIF_CFG_DEV0_EPF0_VF0_DEVICE_CAP2` before that register's remaining shifts and masks.

Visible address-block comments divide the content into:

- Tail of `nbio_pcie0_pswuscfg0_cfgdecp`, covering PCI bridge-style bus, I/O, memory, prefetchable-memory, secondary-status, and subsystem-ID fields.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, covering root-complex bridge window/status fields, slot capability/control/status fields, and root-complex subsystem-ID capability fields.
- `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, covering endpoint function 0 PCI config header fields, power-management capability, PCIe capability, MSI/MSI-X, vendor-specific and virtual-channel enhanced capabilities, device serial number, AER, resizable BARs, power budgeting, dynamic power allocation, secondary PCIe capability, lane equalization, ACS, PASID, multicast, LTR, ARI, SR-IOV, DLF, 16 GT/s PHY, PCIe margining, VF resizable BAR, and 32 GT/s link capability/control/status fields.
- Start of `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp`, covering virtual-function 0 config header fields and PCIe capability fields through the beginning of `DEVICE_CAP2`.

## APIs And Data Defined

The exported API is a flat generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT`: low bit position for a named field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major register families visible in this chunk:

- PCI bridge and root-complex windowing: `PSWUSCFG0_*` and `BIF_CFG_DEV0_RC_*` macros define primary/secondary/subordinate bus numbers, secondary latency timer, I/O base/limit, memory base/limit, prefetchable base/limit including upper 32-bit pieces, secondary status, SSID capability list, and subsystem vendor/device IDs.
- Slot capability/control/status: `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, and version-2 slot fields describe hotplug indicators, power controls, attention button events, MRL/presence/power-fault events, command-completed and data-link-change interrupts, slot power limit fields, physical slot number, and interlock controls.
- Endpoint config header: `BIF_CFG_DEV0_EPF0_*` and `BIF_CFG_DEV0_EPF0_VF0_*` define vendor/device IDs, command/status bits, class-code bytes, cache/latency/header/BIST, BARs 1-6, CardBus CIS pointer, adapter/subsystem ID, ROM base address and validation fields, capability pointer, interrupt line/pin, min grant, and max latency.
- PCI power-management capability: PM capability list, PM capability flags, data select/scale, PME support/status/enable, power-state control, bridge extensions, B2/B3 support, and soft-reset controls.
- PCIe base capability: PCIe capability list/header, device capability/control/status, link capability/control/status, device/link capability 2, device/link control 2, and link status 2 fields. These include payload sizes, read request size, relaxed ordering, no-snoop, FLR, completion timeout, LTR enable, atomic operation enablement, link speed/width, ASPM/PM state, retrain/link disable, equalization state, DRS, OBFF, emergency power reduction, and lane/equalization telemetry.
- Interrupt capabilities: MSI fields cover message control, 32-bit and 64-bit message address/data, mask, and pending bits. MSI-X fields cover table size, function mask, enable, table offset/BIR, and PBA offset/BIR.
- Extended PCIe capabilities: vendor-specific headers, VC port/resource controls, device serial number, AER uncorrectable/correctable error status/mask/severity, AER capability/control, header/TLP prefix logs, resizable BAR controls, power budget fields, DPA controls and per-substate allocations, secondary capability link/lane equalization, ACS, PASID, multicast, LTR, ARI, SR-IOV, DLF, 16 GT/s PHY, margining, VF resizable BAR, and 32 GT/s fields.
- SR-IOV and VF support: physical function fields define VF enable/migration/ARI/cache-line-size controls, initial/total/active VF counts, first VF offset, VF stride, VF device ID, page-size selection, VF BARs, and migration-state-array offset. The chunk then starts the VF0 config-space mirror with its own header, PCIe capability, device/link control/status, and the first `DEVICE_CAP2` shifts.

## Control Flow

There is no local runtime control flow. The only ordering is generated register-map order: bridge/root-complex fields, endpoint physical-function fields, then virtual-function fields.

Typical external use is:

1. A C file includes `nbio_4_3_0_offset.h` for register offsets and this `nbio_4_3_0_sh_mask.h` header for field masks/shifts.
2. Consumer code names a register and field through macros such as `REG_SET_FIELD`, direct mask operations, or generated SOC15 register helpers.
3. Token-pasting expands the register and field names to the constants in this file.
4. Runtime code reads, modifies, writes, or polls the corresponding NBIO/PCIe configuration register.

Visible consumers for this exact header include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` and the SMU13 power-management files `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`. For fields inside this chunk, `nbio_v4_3.c` directly uses `BIF_CFG_DEV0_EPF0_DEVICE_CNTL2__LTR_EN_MASK` when toggling LTR and writes `regBIF_CFG_DEV0_EPF0_PCIE_LTR_CAP` during LTR setup.

## State And Data Effects

This chunk itself has no mutable software state and no side effects. The macros are immutable compile-time data.

The constants describe hardware state that can be observed or changed by external consumers:

- PCI bus/resource state: bus numbering, I/O and memory aperture base/limit registers, prefetchable upper address registers, and secondary status flags.
- Endpoint identity and resource state: vendor/device IDs, class code, BARs, ROM address/enable, subsystem IDs, interrupt pins/lines, and command/status bits for I/O, memory, bus mastering, parity, SERR, fast back-to-back, interrupt disable, and error reporting.
- PCIe link/device state: maximum payload/read sizes, FLR initiation, transaction pending, link speed/width, link training, data link active, bandwidth-management interrupts, equalization completion/phase/downstream-port status, retimer presence, DRS signaling, and 16 GT/s or 32 GT/s capability/control/status.
- Power and latency state: PCI PM state/PME, slot power limit, LTR capability/control, DPA substate allocations, power-budget selected data, and emergency power reduction capability/initiation.
- Error and diagnostic state: AER uncorrectable/correctable status/mask/severity bits, ECRC controls, header and TLP prefix logs, lane error status, local/RTM parity mismatch status, and data-link feature exchange status.
- Virtualization and isolation state: ACS source validation/translation blocking/redirect/direct-translated-P2P/Egress control bits, PASID enable/execution/privileged mode, ARI controls, multicast controls, SR-IOV VF enable/count/stride/BAR/page-size controls, and VF0-visible capability/control/status fields.

## Dependencies

- Register offsets, config-space addresses, and SOC15 register identifiers are defined outside this chunk in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`.
- Runtime access semantics come from AMDGPU helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15_PREREG`, and `REG_SET_FIELD`, not from this header.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` includes this header and depends on its field constants for NBIO setup, including LTR enable/disable handling.
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c` include the same offset and shift/mask headers as part of SMU13 platform support.
- Correct behavior also depends on external PCIe/NBIO hardware documentation for reset values, legal enum encodings, access permissions, write-one-to-clear behavior, sticky status bits, reserved-bit handling, and timing requirements. None of those are encoded in this chunk.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can compile cleanly while causing driver code to write, clear, or poll the wrong PCIe/NBIO bit.
- Macro spelling is an API surface. Register prefixes such as `BIF_CFG_DEV0_EPF0`, `BIF_CFG_DEV0_EPF0_VF0`, and `BIF_CFG_DEV0_RC`, plus generated suffixes such as `__SHIFT` and `_MASK`, must stay stable for token-pasted consumers.
- Boundary risk: line 34377 starts after earlier `PSWUSCFG0_SUB_BUS_NUMBER_LATENCY` shift definitions. A report or validator that reads only this chunk sees the `SECONDARY_LATENCY_TIMER` shift and all masks, but not the `PRIMARY_BUS`, `SECONDARY_BUS`, or `SUB_BUS_NUM` shifts.
- Boundary risk: line 36840 ends in the middle of `BIF_CFG_DEV0_EPF0_VF0_DEVICE_CAP2`. Later shifts and every mask for that register continue after the requested range.
- Fields whose hardware names end in `MASK` produce macro names ending in `_MASK_MASK`, for example AER mask registers. This looks redundant but is the generated spelling and must not be normalized.
- Many fields are status, interrupt, or event bits. Misusing masks for `*_STATUS`, `*_PENDING`, `*_DET`, `*_ABORT`, `*_ERR`, `*_CLEAR`, or `*_MASK` fields can produce lost PCIe errors, stuck interrupt state, bad hotplug handling, or incorrect error-reporting policy.
- Control and capability registers are adjacent and similarly named. Confusing `*_CAP` with `*_CNTL`, or physical-function `BIF_CFG_DEV0_EPF0_*` fields with VF mirror `BIF_CFG_DEV0_EPF0_VF0_*` fields, can silently target the wrong config-space view.
- Multi-bit values such as BAR sizes, link speed/width, payload size, read request size, power limits, table sizes, VF counts/strides, page sizes, PASID width, ACS egress vector control, margining commands, and equalization presets require caller-side range checks before shifting. These macros only provide bit layout.
- Full-register masks such as `0xFFFFFFFFL` describe 32-bit fields and logs. Changing literal widths or signedness may affect packing on different C integer widths.
- Repetition is intentional. Similar PF/VF and BAR1-BAR6/lane0-lane15 patterns should not be deduplicated by hand because each name maps to a distinct hardware field.

## Unresolved Cross-Chunk References

- The beginning of `nbio_pcie0_pswuscfg0_cfgdecp` and the first shifts for `PSWUSCFG0_SUB_BUS_NUMBER_LATENCY` are before line 34377.
- The remainder of `BIF_CFG_DEV0_EPF0_VF0_DEVICE_CAP2`, including `EMER_POWER_REDUCTION_INIT_REQ`, `FRS_SUPPORTED`, and all masks, continues after line 36840.
- Later VF0 PCIe capability registers after `DEVICE_CAP2` are outside this chunk, so this range does not provide a complete VF0 capability map.
- Register offsets, base indexes, include guard close, and any later NBIO address blocks are outside this chunk.
- Legal enum values for fields such as device/link speeds, DRS signaling, OBFF, completion-timeout values, power states, DPA transition latency, SR-IOV migration state, lane margining commands, and equalization presets are not visible here.
- Access types, reset values, write-one-to-clear semantics, reserved-bit rules, and programming sequences must be resolved from hardware documentation or consuming driver code outside this generated shift/mask slice.
