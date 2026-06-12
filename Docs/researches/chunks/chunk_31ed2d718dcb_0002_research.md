# Chunk Research: chunk_31ed2d718dcb_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 2542-4962

## Scope

This chunk is a generated AMD NBIO register bitfield header segment. It contains only preprocessor constants: 2,157 `#define` entries in the requested range, split into 1,076 `__SHIFT` constants and 1,081 `_MASK` constants. There are no functions, structs, enums, executable statements, initialization routines, or direct control-flow constructs in this chunk.

The line range starts inside the `PSWUSCFG0_0_IRQ_BRIDGE_CNTL` register block inherited from the previous chunk and continues through a large `PSWUSCFG0_0` PCI/PCIe capability map. At line 4657 it crosses an address-block comment into `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, beginning the `BIF_CFG_DEV0_EPF0_0` PCI config-space field definitions. The range ends mid-register in `BIF_CFG_DEV0_EPF0_0_LINK_STATUS`; only the first two shift definitions for that register are visible here.

## APIs And Exported Surface

The exported API is a macro namespace consumed by C code that needs to pack, extract, compare, or update hardware register fields. Each field generally appears as:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit offset.
- `<REGISTER>__<FIELD>_MASK`, giving the bit mask in register-width form.

The visible `PSWUSCFG0_0` macro families cover PCI bridge/configuration fields and PCIe capability structures, including:

- Bridge and vendor/adapter capability metadata: `EXT_BRIDGE_CNTL`, `VENDOR_CAP_LIST`, `ADAPTER_ID_W`.
- Power management capability and status/control fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
- PCIe base capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`.
- PCIe capability 2/link 2 fields: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- MSI and subsystem/vendor capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data fields, `SSID_CAP_LIST`, `SSID_CAP`, `MSI_MAP_CAP_LIST`, `MSI_MAP_CAP`.
- PCIe extended capability headers and payloads: vendor-specific, virtual-channel, device serial number, advanced error reporting, secondary PCIe, ACS, multicast, LTR, ARI, L1 PM substate, ESM, data-link feature, PHY 16GT, margining, CCIX, and CCIX transfer fields.

The visible `BIF_CFG_DEV0_EPF0_0` macro families begin a separate endpoint-function PCI config-space namespace:

- Standard PCI header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, min grant, and max latency.
- Early capability fields through `PMI_*`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, and the beginning of `LINK_CNTL`/`LINK_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows hardware register layout order:

1. Completion of the `PSWUSCFG0_0_IRQ_BRIDGE_CNTL` masks that began before line 2542.
2. Sequential PCI/PCIe capability definitions for `PSWUSCFG0_0`.
3. Extended capability definitions, including repeated per-lane blocks for equalization, ESM, 16GT PHY, margining, and CCIX-related fields.
4. Transition to a new address block comment at line 4657.
5. Start of `BIF_CFG_DEV0_EPF0_0` standard PCI config-space and capability definitions.

Consumers provide all runtime behavior by including this header and using the constants with register access helpers, usually read/modify/write operations or field extraction helpers elsewhere in the AMDGPU driver.

## State And Data Model

This chunk models register state indirectly. It does not allocate or mutate software state. The constants describe how to address bitfields inside hardware or PCI config-space registers.

Important state domains represented here include:

- PCI command/status state: I/O, memory, bus-master, parity, SERR, interrupt disable, capability list, error status, and transaction state fields.
- PCIe device/link state: payload size, read-request size, error enables, FLR/initiate-reset bits, link speed, link width, ASPM/PM controls, retraining, bandwidth-management interrupts, and negotiated link status.
- Power management state: power state, PME enable/status, D-state support, auxiliary current, bus-power enable, and data select/scale fields.
- Advanced error reporting state: uncorrectable/correctable status, masks, severity, first-error pointer, ECRC controls, multiple header logging, TLP prefix logging, and lane error reporting.
- Lane training/equalization state: per-lane downstream/upstream port preset, receiver preset hints, 16GT equalization control, 20GT/25GT ESM lane equalization fields, and margining control/status fields for lanes 0-15.
- Extended PCIe features: ACS, multicast, LTR, ARI, L1 PM substates, ESM capability groups, data-link feature exchange, CCIX headers/capabilities/control/status, and transfer capability/control.

Masks are expressed with `L` integer suffixes. Most masks are 16-bit or 32-bit values, but consumers should still use integer types wide enough for the target register value and avoid signed-extension assumptions when composing values.

## Dependencies

This chunk depends on the broader generated header context:

- The include guard and file-level generator disclaimer are outside this range.
- Register address or offset macros are likely defined in sibling headers or earlier/later parts of the same generated ASIC register set. This chunk only defines field shifts and masks, not register addresses.
- It is intended for Linux AMDGPU/NBIO code that includes ASIC register headers and uses common register macros/helper functions to apply masks and shifts.
- The semantic meaning of each field comes from PCI, PCIe, CCIX, and AMD NBIO hardware specifications; this header only encodes bit positions.

There are no local includes or direct references to functions, types, or symbols inside the chunk.

## Risks And Review Notes

- Because this is generated hardware metadata, hand edits are high risk. A one-bit shift or mask error can cause incorrect PCIe capability reporting, broken link training, bad power-management behavior, false error status interpretation, or unintended FLR/link control operations.
- The chunk starts in the middle of `PSWUSCFG0_0_IRQ_BRIDGE_CNTL`; the corresponding shift definitions are in the previous chunk, while this chunk begins with remaining masks. Any merged report should treat that register as cross-chunk.
- The chunk ends in the middle of `BIF_CFG_DEV0_EPF0_0_LINK_STATUS`; masks and remaining fields for that register continue in the next chunk. Consumers need both chunks for the complete register definition.
- Repeated lane blocks for lanes 0-15 are mechanically patterned. These are easy to audit by pattern, but also vulnerable to copy/generator drift where one lane has a mismatched mask, shift, or speed suffix.
- Several capability groups have similarly named fields across `PSWUSCFG0_0` and `BIF_CFG_DEV0_EPF0_0`. Namespace prefixes are the main disambiguator; accidental prefix substitution would silently target the wrong register block.
- Some control fields are operationally sensitive, including `INITIATE_FLR`, `RETRAIN_LINK`, error masks/severity, CCIX/ESM controls, and L1 PM substate controls. Incorrect use by consumers can alter device/link behavior, not just read status.

## Unresolved Cross-Chunk References

- Previous chunk: completes the beginning of `PSWUSCFG0_0_IRQ_BRIDGE_CNTL`, including shift definitions and earlier PCI bridge/configuration fields.
- Earlier/later chunks: provide file-level include guard context, register-address definitions if present, and other NBIO register families outside this range.
- Next chunk: completes `BIF_CFG_DEV0_EPF0_0_LINK_STATUS` and continues the `BIF_CFG_DEV0_EPF0_0` endpoint function capability map.
- External source files: actual readers/writers of these macros must be inspected elsewhere in the AMDGPU driver to determine which fields are read-only status, write-one-to-clear, write-sensitive controls, or firmware-owned values.
