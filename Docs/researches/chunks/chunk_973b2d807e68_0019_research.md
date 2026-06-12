# Chunk Research: chunk_973b2d807e68_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 44543-46962

## Scope

This chunk is a generated DCN 3.1.6 shift/mask header segment. It contains preprocessor definitions for bit-field positions (`__SHIFT`) and bit masks (`_MASK`) only; there are no C functions, structs, enums, inline helpers, or executable statements.

The range starts inside the `DP_AUX4` register-family area with AUX DPHY receive status, AUX GTC synchronization, and AUX PHY wake-control fields. It then covers address blocks for DIO I2C, DIO miscellaneous control/status, DIO perfmon instance 18, general DCIO/UNIPHY link controls, DCIO chip GPIO/pad controls, all `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED0-57`, and the beginning of `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0-45`. The chunk ends on the `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED45__...__SHIFT` definition; the corresponding mask and later UNIPHY1 reserved entries are outside this requested range.

## APIs And Data Defined

- The public API surface is a set of generated `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,151 `#define` directives: 1,076 shift definitions and 1,075 mask definitions. The one-definition imbalance is caused by the requested line range ending after the shift definition for `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED45`.
- Field values are compile-time constants used by AMD display register helper macros to pack, update, read, or test bit fields in MMIO registers whose offsets are supplied by the matching `dcn_3_1_6_offset.h`.
- Major register groups visible in this range:
  - `DP_AUX4_AUX_*`: AUX DPHY receive state/timing, AUX GTC sync control, GTC error thresholds, controller/status bits, reply/error decode bits, and AUX PHY wake request/acknowledge bits.
  - `DC_I2C_*`: software I2C control/arbitration, interrupt control, software and hardware DDC status, DDC1-DDC5 speed/setup timing, transaction descriptors 0-3, data, EDID detect, and read-request interrupts for DDC1-DDC6/DDCVGA.
  - `DIO_*` and `DIG_SOFT_RESET`: scratch registers, memory power status/control, DIO clock controls, DIO power management, per-DIG soft reset bits, HDMI RX status timer control, PSP/generic interrupt status or clear fields, and link A-F control bits.
  - `DC_PERFMON18_*`: perf counter control, counter-state selection, perfmon enable/clear/window/manual trigger fields, counter-value interrupt status/control, and counter high/low value fields.
  - `DC_GENERICA`, `DC_GENERICB`, `DCIO_*`, `DC_REF_CLK_CNTL`, `UNIPHY[A-G]_*`: general DCIO GPIO-style fields, clock/reference control, UNIPHY link enable/mux fields, channel crossbar selectors, write-command delay, pinstrap, intercept-state, genlock/swaplock pad control, and DCIO soft reset bits.
  - `DC_GPIO_*`, `PHY_AUX_CNTL`, `AUXI2C_PAD_ALL_PWR_OK`: generic/DDC/DDCVGA/GENLK/HPD GPIO mask, input, enable, output, power-sequence, pad-strength, AUX control, RX enable, pull-up enable, and AUX/I2C pad power-good fields.
  - `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED*` and `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*`: opaque 32-bit reserved macro-control fields using shift `0x0` and mask `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. It affects behavior through macro expansion in consumers that combine register offsets with these shift/mask constants.

The normal consuming flow is:

1. DCN 3.1.6 code includes `dcn_3_1_6_offset.h` and this `dcn_3_1_6_sh_mask.h`.
2. Register-field helper macros token-paste register and field names into the `__SHIFT` and `_MASK` constants defined here.
3. Callers use those constants to compose read-modify-write masks, extract status values, acknowledge interrupts, program timing fields, or update hardware-control fields.

Incorrect constants in this chunk can change later control flow indirectly by causing polling loops, interrupt handling, link setup, AUX/I2C transactions, GPIO programming, reset sequencing, or perfmon logic to observe or modify the wrong bits.

## State And Data Effects

- The header has no mutable software state and performs no reads or writes by itself.
- The constants describe hardware register fields. Mutable state lives in the underlying DCN/DIO/DCIO/AUX/I2C/UNIPHY/GPIO/perfmon hardware registers accessed by consumers.
- Hardware state represented here includes AUX channel 4 receive/GTC sync/wake state, DC I2C transaction and DDC status state, DIO clocks/resets/power/interrupts, DCIO reference and UNIPHY link routing controls, GPIO pad configuration, HPD/DDC/AUX pin controls, and reserved UNIPHY macro-control storage.
- Many definitions are paired by naming convention: a field should generally have both `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. This range has a chunk-boundary exception at its final line.
- Reserved UNIPHY macro-control fields deliberately expose all 32 bits as one field (`SHIFT 0`, `MASK 0xFFFFFFFFL`), so consumers should treat their semantics as hardware- or generator-defined rather than infer subfields from this header.

## Dependencies

- Direct repository consumers of this exact header are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`.
- The companion offset contract is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`; this chunk only defines field shifts and masks, not register addresses.
- Token-pasting register helper layers in the AMD display code depend on exact macro spelling, including register names, instance suffixes, field names, and `__SHIFT`/`_MASK` suffix patterns.
- AUX/I2C/DDC behavior depends on higher-level AMD display AUX and DDC code that sequences transactions, interprets status/error bits, and acknowledges interrupt fields.
- GPIO, HPD, GENLK, AUX, DDC, UNIPHY, and DIO reset/power controls are hardware-facing definitions. Their safe ordering and legal values are defined by the DCN 3.1.6 hardware contract and surrounding driver code, not by this header segment.

## Risks And Invariants

- Numeric fidelity is the core invariant. A wrong shift or mask can compile cleanly while corrupting unrelated bits or failing to update the intended field.
- Shift/mask pairs must stay aligned. A mask with the wrong bit position or width relative to its shift can break `REG_SET`, `REG_UPDATE`, extraction, and polling helpers.
- Repeated instance patterns are easy to mis-edit. DDC1-DDC5 setup/speed/status, DDC1-DDC6/DDCVGA read-request interrupts, DIG reset bits, link A-F controls, UNIPHY A-G controls, and GPIO DDC/HPD/AUX groups must preserve their instance numbering and bit positions.
- Interrupt-like fields often appear as status, ack, and mask bits in the same register. Confusing these fields can leave interrupts unacknowledged or masked unexpectedly.
- Reset, power, clock, and pad-control fields are high-impact because they can affect link bring-up, AUX/DDC access, HPD detection, display timing support, and firmware-visible I/O state.
- The generated reserved UNIPHY definitions should not be interpreted as stable public subfields. They likely reserve opaque register space while keeping generated register tables complete.
- This source is generated. Manual edits have a broad blast radius and should generally be avoided unless synchronized with the authoritative register database or a documented hardware workaround.

## Unresolved Cross-Chunk References

- Lines before 44543 contain earlier `DP_AUX4` definitions and likely the address-block context for the AUX4 register family.
- Lines after 46962 contain the missing `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED45__UNIPHY_MACRO_CNTL_RESERVED_MASK`, the rest of UNIPHY1 reserved entries, later UNIPHY reserved blocks, and the eventual end of the header.
- Register offsets and base indices for all visible fields are defined outside this chunk in `dcn_3_1_6_offset.h`.
- Runtime sequencing and field interpretation are implemented outside this header in DCN 3.1.6 resource setup, DMUB access code, AUX/DDC/I2C paths, GPIO/HPD/link-management code, interrupt handling, and perfmon users.
- The generator source or hardware register database that explains reserved fields, field legality, and block ordering is not visible in this chunk.
