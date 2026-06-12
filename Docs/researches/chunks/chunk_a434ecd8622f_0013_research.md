# Chunk Research: chunk_a434ecd8622f_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 29290-31730

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, storage objects, inline helpers, or executable statements. The constants define bit positions (`__SHIFT`) and bit masks (`_MASK`) for hardware register fields.

The visible range starts inside `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0`, covers the remainder of a large `IOMMU_L2MMIO0` MMIO/IOMMU block, covers IOAPIC MMIO/indexed redirection-table registers, and then begins the `BIF_CFG_DEV0_RC1` PCIe root-complex configuration block. It ends inside `BIF_CFG_DEV0_RC1_SLOT_STATUS`, before all masks for that register are visible.

There are 2,108 visible `#define` lines in this chunk.

## APIs And Constants

The exported API surface is a set of preprocessor macros named:

`<REGISTER>__<FIELD>__SHIFT`
`<REGISTER>__<FIELD>_MASK`

Consumers pair these macros with register address macros from the matching NBIO offset/SMN headers and token-pasting field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, or SOC15 register-table helpers. This header provides field layout only; it does not provide register access code.

Major register groups visible in this chunk:

- `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0` and `CNTRL_1`: IOMMU enable and behavior flags including event logging/interrupts, command-buffer enablement, PPR and GA controls, guest translation, SMIF/GAM features, timeout and queue fields, DTE segmentation, MARC, stop-mark, DVM error, EPH, hardware prefetch, and reserved fields.
- `IOMMU_L2MMIO0_IOMMU_MMIO_EXCL_*`: low/high base and limit fields for IOMMU MMIO exclusion ranges, including enable/allow flags and 4 KiB-aligned low address fields.
- `IOMMU_L2MMIO0_IOMMU_MMIO_EFR_0` and `EFR_1`: extended feature reporting fields for prefetch/PPR/XT/NX/GT/IA/GA/HE/PC, host and guest address translation sizes, GLX/SMIF/GAM capabilities, PPR/GA/event overflow features, DVM error support, PAS maximum, user/snoop/HA/EPH/HD support, V2 HD disable support, and invalidation IOTLB type support.
- IOMMU queue/base/status registers: PPR base, PPR_B base, event_B base, GA log base/tail pointer, command/event/PPR/GA/PPR_B/event_B head and tail pointers, PPR auto-response, early overflow controls, and `IOMMU_MMIO_STATUS_0/1`.
- IOMMU hardware error and SMI filter registers: hardware error upper/lower/status fields, four SMI filter base-limit pairs, and DSFX/DSCX/DSSX data registers.
- Device table and MARC ranges: `DEVTBL_1_BASE` through `DEVTBL_7_BASE` low/high pairs and four `IOMMU_MARC_*` base/relocation/length low/high register sets.
- IOMMU MMIO MSI and misc capability registers: `CAP_MISC`, `CAP_MISC_1`, `MSI_CAP`, `MSI_ADDR_LO/HI`, `MSI_DATA`, `MSI_MAPPING_CAP`, and `CONTROL_W`.
- IOMMU performance counters: global counter config, PASID/domain/device ID bank locks, bank 0 and bank 1 counters 0-3, counter source selectors, PASID/domain/device match fields, and counter report fields.
- IOAPIC MMIO/index block: `IOAPICMIO_INDEX`, `IOAPICMIO_DATA`, `IRQ_PIN_ASSERTION_REGISTER`, `EOI_REGISTER`, `IOAPIC_ID_REGISTER`, `IOAPIC_VERSION_REGISTER`, `IOAPIC_ARBITRATION_REGISTER`, and redirection table entries.
- IOAPIC redirection table entries 0-31: each low word exposes vector, delivery mode, destination mode, delivery status, pin polarity, remote IRR, trigger mode, and mask fields; each high word exposes the destination field.
- `BIF_CFG_DEV0_RC1` PCI/PCIe root-port configuration registers: vendor/device IDs, command/status, revision/class/header/BIST, bridge bus and range windows, bridge controls, PM capability/status-control, PCIe capability, device capability/control/status, link capability/control/status, slot capability/control/status, and interrupt line/pin fields.

The IOMMU and IOAPIC blocks use a mix of full 32-bit masks, 20-bit upper address fragments, 4 KiB-aligned low address fields, single-bit status/control flags, and packed multi-bit fields. The `BIF_CFG_DEV0_RC1` block mirrors standard PCI and PCI Express capability layouts, with 8-bit, 16-bit, and 32-bit register fields represented as C integer constants.

## Control Flow

There is no direct control flow in this header slice. Its ordering is declarative and generated:

- A comment names a register or address block.
- The register's `__SHIFT` constants are emitted first.
- The matching `_MASK` constants follow.
- Repeated hardware instances use the same field layout with indexed names, for example `REDIRECTION_TABLE_ENTRY_LOW_0` through `LOW_31` and `IOMMU_MMIO_COUNTER_BANK_<bank>_CNT_<counter>`.

Runtime control flow is only indirect. Driver code includes this header, reads a hardware register, uses these masks and shifts to extract or update fields, then writes the result back. The chunk itself does not encode ordering requirements for programming IOMMU queues, IOAPIC redirection entries, or PCIe capability registers.

## State Model

The macros do not store software state. They describe the layout of hardware state in NBIO 7.0 registers.

Visible state domains include:

- IOMMU enable/configuration state, including translation enablement, logging, interrupts, command/PPR/GA queue behavior, exclusion windows, extended capabilities, and status bits.
- IOMMU queue pointer state for command, event, PPR, guest-address, PPR_B, and event_B queues.
- IOMMU address and table state for device-table bases, exclusion ranges, PPR/event/GA log bases, MARC base/relocation/length windows, MSI address/data, and performance-counter match filters.
- IOMMU fault/error state through hardware error address/status fields, event/PPR overflow controls, and status bits.
- IOAPIC state for interrupt assertion, end-of-interrupt, APIC ID/version/arbitration, and per-redirection-entry routing/masking/polarity/trigger settings.
- PCIe root-complex configuration state for bridge command/status, bus numbering, memory/IO/prefetchable windows, PM capability, PCIe capability, link state, device controls, and hotplug/slot status.

Some fields are read-only status or capability bits, some are writeable control bits, and some are address/counter data fields. The header does not distinguish access permissions beyond field names.

## Dependencies

- Direct local include sites visible in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- The matching generated default header, `nbio_7_0_default.h`, provides reset/default values for many registers in this chunk, including the IOMMU MMIO, IOAPIC, redirection-table, and `BIF_CFG_DEV0_RC1` families.
- The matching offset header, `nbio_7_0_offset.h`, provides actual register addresses and base indices for the same hardware blocks. For example, the IOMMU L2MMIO registers appear under the `nbio_iohub_iommu_l2mmio_l2mmiocfg` address block, with offset names that omit the `IOMMU_L2MMIO0_` field-prefix component.
- AMDGPU SOC15 register helpers provide the mechanics for reading and writing these registers. This chunk assumes those helpers' token-pasting conventions remain compatible with the exact generated macro names.
- Semantic dependencies include AMD NBIO 7.0 register definitions, AMD IOMMU behavior, IOAPIC redirection-table semantics, and PCI/PCI Express bridge/capability specifications.

## Risks And Invariants

- Boundary risk: line 29290 starts after the first six `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0` shift definitions. Complete analysis of `CNTRL_0` needs the previous chunk for `IOMMU_EN`, `HT_TUN_EN`, `EVENT_LOG_EN`, `EVENT_INT_EN`, `COM_WAIT_INTEN`, and `INV_TIMEOUT` shifts.
- Boundary risk: line 31730 ends after only three `BIF_CFG_DEV0_RC1_SLOT_STATUS` masks. The remaining slot-status masks and the following root-control/root-capability/root-status definitions are in the next chunk.
- Exact macro spelling is part of the source-level ABI for token-pasting helper macros. Renaming a register, field, `__SHIFT`, or `_MASK` macro can break consumers even if the numeric value is unchanged.
- Shift/mask pairs must stay aligned. A wrong mask in this header can silently corrupt adjacent hardware bits during field updates, especially in packed control registers such as IOMMU control, PPR overflow, IOAPIC redirection lows, PCI command/status, PCIe device control, link control, and slot control.
- Access width matters. The chunk mixes 8-bit, 16-bit, and 32-bit PCI config fields with 32-bit MMIO-style fields; consumers must use the proper register access path and width from the companion offset/register-access layer.
- Address fields are split across low/high registers and often reserve low alignment bits. Consumers must combine low and high portions according to the hardware spec rather than treating each macro as an independent full address.
- Redirection-table low entries are repeated 32 times and should remain structurally identical except for the numeric suffix. Generation drift in one entry could misroute or mask a single interrupt pin.
- IOAPIC fields such as mask, trigger mode, polarity, remote IRR, and delivery status have hardware-defined read/write or read-only behavior not represented here. Write code must preserve reserved and status bits correctly.
- PCIe write-sensitive fields are present, including command enables, bridge controls, link disable/retrain, error reporting enables, hotplug interrupts, and slot power/indicator controls. Incorrect use can affect link behavior, interrupt delivery, bridge decoding, or device visibility.
- High-bit masks use `L`-suffixed hexadecimal constants such as `0xC0000000L` and full-width `0xFFFFFFFFL`. Kernel consumers generally handle these as register bitfields, but validation or code generation should avoid signedness assumptions.
- This is generated hardware ABI content. Manual changes should be treated as high risk unless synchronized with the authoritative register database and companion default/offset headers.

## Unresolved Cross-Chunk References

- Previous chunk: required for the beginning of `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0` and for preceding IOMMU MMIO base registers such as device-table, command, and event base definitions.
- Next chunk: required for the rest of `BIF_CFG_DEV0_RC1_SLOT_STATUS`, the following PCIe root-control/root-capability/root-status and later PCIe capability registers, and any `BIF_CFG_DEV0_RC1` definitions after slot status.
- Companion address/default headers: required to map these field macros to register offsets, SMN/MMIO base indices, and reset values.
- Runtime consumers: only include sites are visible in this chunk-level scan; the exact runtime paths that program IOMMU queues, IOAPIC redirection entries, and the `BIF_CFG_DEV0_RC1` PCIe root-port registers are outside this slice.
- Field value enumerations are not defined here. Meanings for multi-bit encodings such as IOMMU queue lengths, event/PPR feature values, IOAPIC delivery modes, PCIe payload sizes, link speeds, link widths, PM states, and slot power scales must come from hardware or PCI/PCIe specifications.
