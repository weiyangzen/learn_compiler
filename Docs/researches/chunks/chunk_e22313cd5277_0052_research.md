# Chunk Research: chunk_e22313cd5277_0052

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 123930-126354

## Scope

This chunk is a generated-style AMD NBIO 7.2.0 register shift/mask header segment. It contains only preprocessor constants, not executable C. The visible range starts in the middle of `BIFPLR5_1` PCIe margining definitions, completes several `BIFPLR5_1` CCIX/ESM capability groups, then begins `addressBlock: nbio_pcie0_bifplr6_cfgdecp` and defines many `BIFPLR6_1` PCI/PCIe config-space field masks through the first fields of lane 1 margining status.

## APIs And Data Surface

The API surface is a set of `#define` macros named with the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers are expected to use the `__SHIFT` value for bit positioning and the `_MASK` value for extraction, clearing, or setting fields in memory-mapped or config-space register values. No helper functions or typed structures are introduced in this chunk.

Major register families visible here:

- `BIFPLR5_1_LANE_9_MARGINING_LANE_CNTL` through `BIFPLR5_1_LANE_15_MARGINING_LANE_STATUS`: per-lane PCIe margining control/status fields with common fields `RECEIVER_NUMBER`, `MARGIN_TYPE`, `USAGE_MODEL`, and `MARGIN_PAYLOAD`; status variants mirror these as `*_STATUS`.
- `BIFPLR5_1_PCIE_CCIX_*`: CCIX capability list/header, ESM capability/status/control, per-lane ESM equalization controls for 20 GT/s and 25 GT/s, and CCIX optimized TLP format capability/control.
- `BIFPLR6_1_*`: a new address block for PCI bridge and PCIe config decode registers, starting with standard PCI IDs, command/status/class/header/BIST, bridge bus and memory/io windows, capability pointers, ROM, interrupt and bridge control fields.
- `BIFPLR6_1_PMI_*`, `BIFPLR6_1_PCIE_*`, `BIFPLR6_1_MSI_*`, and `BIFPLR6_1_SSID/MSI_MAP/VENDOR_SPECIFIC/VC/DEV_SERIAL_NUM` families: standard PCI power-management, PCIe, MSI, subsystem, vendor, virtual-channel, and serial-number capability fields.
- `BIFPLR6_1_PCIE_ADV_ERR_*`: AER capability, uncorrectable/correctable status, masks, severities, ECRC controls, header/TLP prefix logs, root error command/status, and error source ID fields.
- `BIFPLR6_1_PCIE_SECONDARY_*`, lane equalization, ACS, multicast, L1 PM substates, DPC, RP PIO, ESM, DLF, PHY 16 GT/s, and margining capability families.

Representative bit layouts:

- Capability-list headers generally use `CAP_ID` at bits 0-15, `CAP_VER` at 16-19, and `NEXT_PTR` at 20-31 for enhanced capabilities; legacy capability-list headers use 8-bit `CAP_ID` and `NEXT_PTR`.
- Per-lane margining controls/status use receiver number bits 0-2, margin type bits 3-5, usage model bit 6, and payload bits 8-15.
- Per-lane equalization control groups repeatedly encode downstream/DSP and upstream/USP TX preset fields in low nibbles or paired nibbles.
- `BIFPLR6_1_PCIE_ESM_CAP_1` through `CAP_7` enumerate supported ESM rates by one bit per 0.1 GT/s-like step, covering visible ranges from 8.0G through 28.0G.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order, which follows hardware register layout:

1. Finish `BIFPLR5_1` lane margining definitions.
2. Define `BIFPLR5_1` CCIX and ESM capability/control/equalization fields.
3. Switch to `addressBlock: nbio_pcie0_bifplr6_cfgdecp`.
4. Define `BIFPLR6_1` PCI config header and capability chains.
5. Define advanced PCIe feature blocks: AER, secondary PCIe, lane equalization, ACS, multicast, L1 PM, DPC, RP PIO, ESM, DLF, 16 GT/s PHY, and margining.

Actual reads, writes, sequencing, locking, polling, and error handling live in driver code that includes this header or in adjacent register offset headers.

## State And Side Effects

These macros describe hardware state but do not store or mutate state themselves.

State categories represented by the fields include:

- Static identity and enumeration state: vendor/device IDs, class codes, capability IDs/versions, serial number, subsystem/vendor IDs.
- Bridge configuration state: command/status, bus numbers, I/O and memory windows, ROM base address, interrupt pins, bridge controls.
- PCIe link/device state: payload size, read request size, error-reporting enables, link speed/width/status, slot/root status, link training and equalization fields.
- Error state: AER uncorrectable/correctable status/mask/severity, header logs, TLP prefix logs, root error state, DPC and RP PIO status/mask/severity/sys-error/exception fields.
- Power-management state: PMI status/control, L1 PM substate capability/control/timing fields.
- Link training and high-speed capability state: lane equalization presets, ESM enable/status/capabilities, DLF exchange capability/status, 16 GT/s parity/equalization status.
- Margining state: port readiness/software readiness and per-lane margining request/status fields.

When used by callers, side effects depend on the target register semantics. For example, writing control bits such as link retrain, ESM enable, DPC control, error masks, or margining payload fields can change hardware behavior even though this header does not perform the access.

## Dependencies

Direct dependencies are preprocessor-only:

- Callers must include this header together with the corresponding NBIO register offset/address header that provides register addresses.
- Callers need register access helpers elsewhere in the AMDGPU DRM driver, typically read/modify/write helpers that combine these masks and shifts.
- Field semantics depend on AMD NBIO 7.2.0 hardware definitions and PCI/PCIe capability layout conventions.

There are no local includes, functions, structs, enums, or build-time feature checks in this chunk.

## Risks

- This is a generated mask header; manual edits are risky because a single incorrect bit mask or shift silently corrupts hardware register access.
- The chunk crosses register-block boundaries. A consumer or researcher reading only this chunk could miss that line 123930 begins inside lane 8/9 margining continuity from a previous chunk and line 126354 stops before lane 1 margining status masks.
- Repeated lane macros are mechanically similar. Copy/paste or generation errors can be hard to see, especially in lane numbers and DSP/USP or downstream/upstream field names.
- Several fields are control bits with hardware side effects when written by callers, including link retraining, error reporting enables, ESM controls, DPC controls, ACS controls, multicast controls, and margining payload controls.
- Reserved/full-width masks such as `0xFFFFFFFFL` expose raw register words; callers must know which bits are safe to write rather than assuming every masked bit is writable.
- The `L` suffix gives these constants C `long` type. On normal kernel targets this is expected, but callers should still avoid signed arithmetic surprises by using the established register helper patterns.

## Unresolved Cross-Chunk References

- Lines before 123930 contain the start of the `BIFPLR5_1_LANE_8_MARGINING_LANE_STATUS` block and likely lane 0-8 margining control/status definitions. This chunk only shows the end of lane 8 status and lanes 9-15.
- Earlier chunks likely define the `BIFPLR5_1` register addresses and preceding PCIe capability groups that contextualize the CCIX/ESM fields visible here.
- Lines after 126354 should complete `BIFPLR6_1_LANE_1_MARGINING_LANE_STATUS` masks and likely continue margining lane blocks for lanes 2-15 plus any remaining BIFPLR6/next-address-block definitions.
- Register access semantics, reset values, volatility, write-one-to-clear behavior, and ordering requirements are not visible in this mask-only chunk; they must be resolved from AMD register documentation or driver call sites.
