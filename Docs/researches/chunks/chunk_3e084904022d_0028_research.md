# Chunk Research: chunk_3e084904022d_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 65974-68383

## Scope

This chunk is a generated AMD NBIO 7.7.0 shift/mask header slice for the `BIFPLR1_0` PCIe/NBIO register namespace. It contains 2,166 `#define` constants and 244 `//REGISTER` grouping comments. There are no C functions, structs, enums, executable statements, include directives, or local conditionals in this range.

The range starts in the middle of `BIFPLR1_0_SECONDARY_STATUS`: the first visible lines are the later shift definitions and all mask definitions for that register. It ends in the middle of `BIFPLR1_0_ESM_LANE_5_EQUALIZATION_CNTL_25GT`, with only the first shift definition for that final register visible. The complete chunk is therefore field metadata rather than a self-contained software module.

## APIs And Data Defined

The public API exposed by this chunk is a large set of preprocessor symbols consumed by AMD register helper macros. Each field is represented by paired constants:

- `BIFPLR1_0_<REGISTER>__<FIELD>__SHIFT`: the bit position of the field.
- `BIFPLR1_0_<REGISTER>__<FIELD>_MASK`: the already-positioned bit mask.

The visible register groups cover several PCI/PCIe configuration and extended-capability families:

- PCI bridge configuration and legacy capability metadata: memory and prefetchable memory base/limit windows, upper prefetchable address dwords, high IO base/limit, capability pointer, ROM base address, interrupt line/pin, external bridge control, vendor capability list, adapter/subsystem ID, and power-management capability/status-control fields.
- Core PCIe capability metadata: capability list, PCIe capability, device/link/slot/root capability, control, and status registers, including second-generation capability/control/status registers such as completion timeout, ARI, atomic operations, IDO, LTR, OBFF, lane equalization, and speed-vector fields.
- MSI and subsystem capabilities: MSI capability list/control/address/data registers, SSID capability, and MSI map capability fields.
- PCIe extended capabilities: vendor-specific extended capability, virtual channel capability/resource control/status, device serial number, AER, secondary PCIe capability, ACS, multicast, L1 PM substates, downstream port containment, data-link feature, PHY 16GT, margining, CCIX, and ESM capability blocks.
- Error reporting and diagnostics: AER uncorrectable/correctable error status, mask, and severity fields; advanced error capability/control; header and TLP prefix log dwords; root error command/status; error source IDs; DPC status/error source; RP PIO status/mask/severity/system-error/exception maps and logs.
- Per-lane link training and signal-integrity metadata: PCIe lane equalization control for lanes 0-15, 16GT lane equalization control for lanes 0-15, margining lane control/status for lanes 0-15, 20GT ESM lane equalization control for lanes 0-15, and the start of 25GT ESM lane equalization control for lanes 0-5.
- ESM/CCIX speed and equalization metadata: PCIe ESM headers/status/control, ESM capability bitmaps for fine-grained data rates, CCIX capability and required/optional ESM support, CCIX ESM status/control, link reach, retimer, calibration, timeout, and per-lane downstream/upstream TX preset fields.

The values are hexadecimal integer literals with `L` suffixes. Field widths range from single-bit flags to full 32-bit payload/log registers using `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. The only local structure is the ordering of preprocessor definitions under generated grouping comments.

The implied external control flow is in AMD GPU/NBIO code that includes this header:

1. Driver code selects a BIFPLR1_0 register address from a companion address or offset header.
2. A register helper macro token-pastes a register and field name into the `__SHIFT` and `_MASK` symbols defined here.
3. The helper reads, writes, or read-modify-writes the PCIe/NBIO register.
4. Hardware state changes or status bits are observed according to the selected PCIe capability, error-reporting, power-management, lane-training, margining, ESM, or CCIX field.

This chunk does not encode ordering rules, polling loops, write-one-to-clear behavior, locking, delays, reset sequencing, or capability discovery logic.

## State And Semantics

The constants have no storage and mutate no software state. They describe hardware register fields whose state is owned by the NBIO/PCIe block.

Visible fields map to several kinds of hardware state:

- Address-window and enumeration state: bridge memory, prefetchable memory, IO ranges, ROM enable/base, bus-facing capability pointers, interrupt routing, and subsystem IDs.
- PCIe link and device policy: payload size, read request size, relaxed ordering, no-snoop, extended tags, completion timeouts, ARI, atomic operation controls, LTR, OBFF, equalization controls, target link speed, ASPM/L1 substates, and slot/root controls.
- Error and containment state: correctable/uncorrectable AER status, masks, severity, root error command/status, DPC trigger/status bits, RP PIO error class maps, system-error routing, exception routing, source IDs, and diagnostic TLP/header logs.
- Virtualization and routing capabilities: virtual channel arbitration/resource controls, ACS capability/control fields, multicast address/receive/block/overlay BAR fields, and MSI/MSI-map data.
- Link training and physical-layer state: lane error status, per-lane equalization presets/cursors, 16GT parity mismatch status, margining receiver/type/usage/payload control and status, ESM-supported data-rate bitmaps, ESM enable/calibration/status, retimer/link-reach fields, and 20GT/25GT lane TX preset metadata.

The masks and shifts are a contract with register helper code. A shift/mask mismatch or a wrong register token can compile cleanly while extracting or overwriting adjacent hardware bits.

## Dependencies

This chunk depends on the rest of the generated NBIO register set for complete use:

- `nbio_7_7_0_offset.h` supplies matching register addresses or offsets; this `_sh_mask` header only provides field positions and masks.
- Nearby generated NBIO headers such as default and SMN/address headers provide reset defaults or alternate address spaces outside this chunk.
- AMD register helper macros elsewhere in the driver use token-pasting conventions like `REG_SET_FIELD`, `REG_GET_FIELD`, or related helpers that expect names in the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` form.
- The semantic meaning of each field comes from PCI/PCIe, AER, ACS, DPC, L1 PM Substates, Lane Margining, Data Link Feature, CCIX/ESM, and AMD NBIO hardware specifications. This header does not state access permissions, sticky-bit behavior, or reset values.

No local dependency is introduced in the requested range; there are no includes or macro definitions other than the field constants themselves.

## Risks And Invariants

- The chunk boundaries split register groups. `BIFPLR1_0_SECONDARY_STATUS` begins before this chunk, and `BIFPLR1_0_ESM_LANE_5_EQUALIZATION_CNTL_25GT` continues after it.
- Many groups repeat mechanically across lanes 0-15. A copied lane number, speed suffix, or upstream/downstream preset token error would be hard to catch by compilation alone.
- `*_STATUS`, `*_MASK`, `*_SEVERITY`, `*_SYSERROR`, and `*_EXCEPTION` groups often use identical bit positions with different semantics. Consumer code must choose the correct group for observing, masking, classifying, escalating, or exempting an error.
- AER, DPC, RP PIO, margining, ESM, and CCIX fields likely have side effects, sticky bits, or sequencing requirements not visible here. Treating each mask as an independent read/write toggle is unsafe without the consumer-side protocol.
- Reserved or capability-advertisement fields must not be repurposed casually. Some fields report hardware support, while similarly named control fields request behavior.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should be applied to unsigned register values. Signed `long` interpretation would be a bug in consumer arithmetic even though these literals are intended as bit patterns.
- Generated headers are brittle under manual edits. Reordering is usually low risk for the preprocessor, but changing values, suffixes, names, or paired shift/mask alignment can silently break hardware programming.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `BIFPLR1_0_SECONDARY_STATUS` comment and its first visible shift definitions: `PCI_66_CAP`, `FAST_BACK_CAPABLE`, and `MASTER_DATA_PARITY_ERROR`.
- The next chunk is needed for the remaining `BIFPLR1_0_ESM_LANE_5_EQUALIZATION_CNTL_25GT` shift/mask definitions and the rest of the 25GT lane equalization series.
- Earlier file ranges are needed to identify the include guard, generation banner, initial BIFPLR1_0 register groups, and any namespace context before line 65974.
- Companion offset/default/SMN headers are required to map these field names to physical or indexed register addresses and reset values.
- Runtime users of these fields are outside this chunk, so access method, sequencing, locking, read/write permissions, sticky-bit clearing rules, and error-handling policy cannot be proven from this slice alone.
