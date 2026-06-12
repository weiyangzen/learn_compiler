# Chunk Research: chunk_664efdbc59d1_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h`
Line range: 8566-11496

## Scope

This chunk is the final 2,931-line slice of the AMD GPU BIF 5.0 register bitfield mask header. It contains preprocessor `#define` constants only, followed by the file's closing include guard line. There are no C functions, structs, enums, storage objects, inline helpers, or executable statements in this range.

The visible content is 2,929 macro definitions: 1,464 names ending in `_MASK` and 1,465 names ending in `__SHIFT`. The one extra shift macro is caused by the chunk beginning inside the `PB1_TX_LANE14_OVRD_REG0` definition group; its matching earlier mask macros are in the previous chunk.

The chunk covers the tail of the per-lane `PB1_TX_LANE14`/`PB1_TX_LANE15` transmit field macros, then broad `PB0_PIF_*` and `PB1_PIF_*` PHY Interface definitions, PCIe core/link-control definitions, MSI-X vector fields, RFE reset/powerdown fields, and BIF impedance-calibration fields.

## APIs And Interfaces

The "API" is a generated-style macro namespace consumed by AMDGPU low-level register access code. Each register field exposes constants in the conventional AMD header shape:

```c
#define REGISTER__FIELD_MASK  0x...
#define REGISTER__FIELD__SHIFT 0x...
```

Callers combine these macros with register offsets from the companion `bif_5_0_d.h` header and with DRM/AMDGPU register helpers that perform masked reads, writes, or field packing. The macros do not evaluate hardware directly; they document bit placement and provide constants for manipulating memory-mapped BIF registers.

Major visible register-family interfaces include:

- `PB0_PIF_*` and `PB1_PIF_*`: duplicated PHY Interface control/status, strap, lane override, command bus, global override, TX/RX power, and lane mapping fields for two PCIe/BIF PHY blocks.
- `PCIE_TX_*`, `PCIE_RX_*`, and `PCIE_FC_*`: transaction/link packet control, sequence/replay, credit advertisement/allocation/status, and error control fields.
- `PCIE_LC_*`: link controller state, link width, speed, equalization, FTS, CDR, lane control, coefficient override, and bandwidth-change fields.
- `PCIEP_*`: PCIe port strap, scratch/debug, port control, error injection, SR-IOV private control, BCH ECC, and hot-plug interrupt fields.
- `PCIEMSIX_*`: MSI-X table vector address/data/control and pending-bit-array fields for vectors 0-3.
- `BIF_RFE_*`, `BIF_PWDN_*`, and `BIF_IMPCTL_*`: reset front-end snoop/reset/powerdown/timeout/MMCFG and impedance-control calibration fields.

## Control Flow

There is no local control flow. At compile time, the preprocessor substitutes these constants wherever included source uses them. Runtime behavior emerges only in external code that selects a register, reads or writes a 32-bit register value, applies a `_MASK`, and shifts by the paired `__SHIFT`.

The implicit control patterns represented by the fields are hardware state machines rather than C branches:

1. PIF TX/RX power management fields select or report lane power behavior in S2, speed-change, off, degraded, unused, init, PLL-off, L1, and similar states.
2. PIF command/status fields expose per-lane `TXPHYSTATUS`, `RXPHYSTATUS`, core ready bits, electrical idle state, reset signals, link speed, powerdown, and PLL power state.
3. Per-lane `PB0_PIF_LANE[0-7]_OVRD` and `PB1_PIF_LANE[0-7]_OVRD` groups expose override values/enables for receiver detection, electrical-idle detection, polarity inversion, link speed, power state, PLL powerdown, reset, data enable, EIE handling, beacon, and CDR-related behavior.
4. `PCIE_LC_*` fields configure link training/retraining, width negotiation, speed negotiation, equalization, CDR, lane reversal/disabling, FTS counts, and link-state history capture.
5. RFE reset/powerdown and impedance fields expose control knobs and status bits for reset propagation, master timeouts, client soft resets, powerdown handshakes, and impedance calibration.

## State And Data

All state in this chunk is declarative bit layout. It does not allocate storage. The mutable state these macros target resides in BIF/PCIe hardware registers outside this header.

The definitions are organized into repeated, symmetry-sensitive groups:

- The first lines continue `PB1_TX_LANE14_OVRD_REG0` and then finish lane 14/15 TX override/status fields. Lane 14 is only partial in this chunk; lane 15 is complete.
- `PB0_PIF_*` defines scratch/debug/strap/control, TX/RX control, global override, command bus, and lane override fields for lanes 0-7.
- `PB1_PIF_*` repeats the same PIF macro pattern for the second PHY block, also lanes 0-7.
- `PCIE*` and `PCIEP*` groups describe PCIe packet, credit, error, link controller, strap, hot-plug, and MSI-X fields.
- The final `BIF_*` groups describe RFE reset/powerdown, master command status, MMCFG routing, impedance override, sampling, RX calibration, TX pulldown calibration, TX pullup calibration, and continuous calibration period.

Field widths range from single-bit flags to full 32-bit values. Common masks include lane bitmaps, small enumerated fields, timer/counter fields, and full-register payloads such as scratch, MSI-X message data, MSI-X high address, and continuous calibration period.

## Dependencies

This header depends on the matching register-address header for complete use. The mask/shift macros name register fields but do not define register offsets. In this ASIC register layout, the companion is expected to be the same-generation BIF address header under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/`.

External dependencies are compile-time consumers in AMDGPU/DRM code that include the header and use kernel register access helpers. Typical dependency direction is from implementation files to this header, not from this header to other code. This chunk itself has no `#include` directives and uses only integer literal macro replacement.

The final line closes the `BIF_5_0_SH_MASK_H` include guard. The opening guard and all preceding macro definitions are outside this chunk, so the chunk is not independently includable as a complete header.

## Risks

The main risk is silent hardware misprogramming from any incorrect constant. A wrong `_MASK` can clear or set unrelated bits in a hardware register; a wrong `__SHIFT` can pack values into the wrong field while still compiling cleanly.

The repeated `PB0`/`PB1` and lane-numbered patterns are vulnerable to copy/paste drift. A single lane suffix, mask bit, or shift value can be inconsistent with neighboring lanes and not be caught by C type checking. The chunk also starts mid-register at `PB1_TX_LANE14_OVRD_REG0`, so audits that assume every register group begins with its first field in this chunk will miss cross-boundary fields.

Several fields affect link training, equalization, CDR, reset, powerdown, MSI-X delivery, hot-plug interrupts, and impedance calibration. Incorrect use by consumers can create device enumeration failures, link instability, lost interrupts, warm/soft reset failures, or platform-specific PCIe compatibility issues.

Because this is a generated-style hardware header, manual edits are high risk unless compared against authoritative AMD register specifications or regenerated data. Formatting changes are low runtime risk but can complicate generated-header diff review.

## Unresolved Cross-Chunk References

The start of `PB1_TX_LANE14_OVRD_REG0` is in the previous chunk. This chunk begins with `TX_DRV_DATA_EN_OVRD_EN_14__SHIFT` and lacks earlier `PB1_TX_LANE14_OVRD_REG0` mask/shift pairs for DCLK and data-enable fields that are needed to understand the complete register.

The include guard opening, file-level generation context, and earlier BIF 5.0 register fields are outside this line range. Consumers need the whole header for complete macro coverage.

The companion register-address definitions are not visible here. Mapping these field masks to actual MMIO offsets requires the matching `bif_5_0_d.h` or equivalent address header and the AMDGPU call sites that use these macros.

The chunk ends at the file footer, so there is no later source chunk for this file. Any file-level merged report should reconcile this chunk with earlier chunks for complete PB/PIF lane coverage and for the header's opening guard/license/generation metadata.
