# Chunk Research: chunk_061effee553b_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 39850-42196

## Scope

This chunk is a late-middle slice of the generated DCN 3.1.5 register shift/mask header. It starts inside the `DME4_DME_CONTROL` field list, then covers all visible field definitions for `DME4_DME_MEMORY_CONTROL`, VPG4 generic-packet registers, DP AUX instances 0 through 4, DC I2C/DDC registers, and the beginning of DIO miscellaneous scratch and memory-power status registers.

The content is data-only C preprocessor material. It contains no functions, structs, enums, inline helpers, or executable statements. The visible API is 2,183 `#define` constants: 1,090 `__SHIFT` macros and 1,093 `_MASK` macros. The mask count is higher because the range begins after several `DME4_DME_CONTROL` shift definitions that are in the previous chunk but includes their corresponding masks at lines 39856-39864.

## APIs And Data Defined

- The public surface is a set of bitfield constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Each `__SHIFT` macro gives the starting bit position for a hardware field. Each `_MASK` macro gives the field mask in a 32-bit register value, using hexadecimal constants with the `L` suffix.
- This header is paired with `dcn_3_1_5_offset.h`; the offset header identifies register addresses, while this chunk identifies the bit positions used to pack and unpack values in those registers.

Major visible register groups:

- `DME4_DME_CONTROL` continuation and `DME4_DME_MEMORY_CONTROL`: metadata requestor/enable/status/clear fields and DME memory power force, disable, current state, and default low-power state fields.
- `VPG4_*`: generic packet access/data bytes, generic-stream-packet frame-update and immediate-update bits for packet slots 0-14, conflict/lock status, memory power controls, ISRC 1/2 packet access/data bytes, and MPEG info word bytes.
- `DP_AUX0_*` through `DP_AUX4_*`: five repeated AUX channel blocks. Each block defines AUX enable/reset/control fields, software transfer controls, register arbitration fields, software and link-service interrupt controls, software and link-service transfer status/error bits, indexed data windows, DPHY TX/RX timing controls and status, GTC sync controls/status/errors, and AUX PHY wake request fields.
- `DC_I2C_*`: global I2C control, arbitration, software status, DDC1-DDC5 hardware status, per-DDC speed and setup fields, transaction descriptors 0-3, indexed data access, EDID-detect control, and read-request interrupt status/ack/mask fields for DDC1-DDC6 and DDCVGA.
- `DIO_*`: scratch register masks for `DIO_SCRATCH0` through `DIO_SCRATCH7` and `DIO_MEM_PWR_STATUS` bits for I2C memory and DP[A-G] memory power states.

The DP AUX instance blocks are intentionally regular. For each visible instance 0-4, the chunk repeats the same field layout with only the `DP_AUX<n>` prefix changed. Consumers can therefore build per-instance register tables with token-pasted names, but the generated macro spelling remains the contract.

## Control Flow

There is no direct runtime control flow in this chunk. Runtime behavior is affected indirectly when DCN 3.1.5 display code uses these macros through register update helpers.

The typical consuming flow is:

1. A DCN 3.1.5 implementation file includes `dcn_3_1_5_offset.h` and `dcn_3_1_5_sh_mask.h`.
2. Register-table macros bind a symbolic register name to its offset and bind each field to the corresponding `__SHIFT` and `_MASK` macros.
3. MMIO helpers read, write, or update register fields by clearing the mask and shifting the new value into place.
4. Hardware blocks react to the programmed fields: VPG packet programming affects infoframe/generic packet transmission, DP AUX fields affect AUX transactions and PHY timing, DC I2C fields affect DDC/EDID transactions, and DIO status bits report power state.

The visible status and interrupt fields also feed polling and interrupt-handling control flow in consumers. Examples include AUX software/link-service done bits, RX timeout/error bits, GTC sync lock/error status, I2C done/nack/timeout/arbitration-lost status, and DDC read-request interrupt acknowledge/mask bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Its constants are compile-time data used to construct hardware register values and to decode values read from MMIO registers.
- Consumer writes can change hardware state in several domains: metadata/DME enable and memory power state, VPG packet update timing, DP AUX channel reset/enable/arbitration/interrupt/PHY/GTC-sync behavior, DC I2C transfer sequencing and DDC line setup, EDID detection, and DIO scratch registers.
- Consumer reads use masks in this chunk to observe hardware state: pending/taken/missed metadata flags, VPG lock/conflict status, AUX request completion and detailed receive errors, GTC sync lock/critical-error conditions, I2C transaction status, DDC hardware-line status, read-request interrupts, and memory power state.
- Several fields are write-one-to-clear or acknowledge style by naming convention, such as `*_CLR`, `*_ACK`, and `*_DONE_USING_*`. Incorrect use of those masks can clear latched hardware state rather than merely inspect it.

## Dependencies

- Direct consumers of `dcn_3_1_5_sh_mask.h` visible in the tree include:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`.
- The constants depend on AMD display register helper conventions that paste register and field names into `*_MASK` and `*__SHIFT` identifiers.
- Closely related ASIC headers such as `dcn_3_1_4_sh_mask.h`, `dcn_3_1_6_sh_mask.h`, `dcn_3_2_0_sh_mask.h`, and `dcn_3_5_0_sh_mask.h` carry similar field layouts, but this file remains the DCN 3.1.5-specific contract.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. A single bad shift or mask can silently program the wrong bit field while still compiling.
- Macro spelling is part of the API. Token-pasting consumers require the register prefix, double-underscore field separator, `__SHIFT` suffix, and `_MASK` suffix to remain exact.
- The chunk starts mid-register. `DME4_DME_CONTROL` masks are visible here, but several corresponding shift macros are in the previous chunk. A local pair-count check will report a mismatch unless it accounts for the boundary.
- Repeated DP AUX instance blocks must stay instance-consistent. Copying a `DP_AUX3` field into the `DP_AUX4` block or changing only one instance would compile in many contexts but misconfigure one physical AUX channel.
- Some fields intentionally alias the same bit position and mask under different names. For example, `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` share bit 16, while DMCU request/pending fields share bit 24. Duplicate masks are not automatically errors.
- Status, interrupt, clear, and acknowledge fields are side-effect sensitive. Consumers must distinguish read-only status bits from write-one-to-clear and acknowledge bits by hardware contract; this header only exposes bit positions.
- The I2C/DDC read-request interrupt register packs many per-DDC occurred/int/ack/mask fields into one 32-bit register. Off-by-four field grouping errors would affect the wrong DDC line.
- The DDC setup and speed fields contain timing and delay masks. Incorrect values can cause EDID/DDC transaction failures that are hard to diagnose from software alone.

## Unresolved Cross-Chunk References

- The beginning of `DME4_DME_CONTROL` is before line 39850, including shift definitions for fields whose masks are visible in this chunk.
- The file continues after line 42196 with the rest of the DIO miscellaneous block and the eventual header terminator.
- Field semantics beyond names, such as legal values, reset defaults, and read/write/clear behavior, are not defined in this chunk and must come from hardware documentation or consuming driver code.
- Absolute register addresses are outside this chunk and must be resolved through `dcn_3_1_5_offset.h` and the base-address machinery used by DCN 3.1.5 display code.
- The generated source database for these masks is not visible, so this chunk cannot independently prove that DCN 3.1.5 values match the ASIC register specification.
