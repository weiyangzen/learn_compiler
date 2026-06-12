# Chunk Research: chunk_7fc2fcff60b5_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`
Line range: 28996-32982

## Scope

This chunk is a generated-style AMDGPU BIF 5.1 register field mask/shift header segment. It contains only C preprocessor `#define` constants, not functions, structs, declarations, or executable code. The constants describe bit masks and shift positions for fields in `PSX80` and `PSX81` PHY/PIF registers.

The chunk starts inside the `PSX80_PHY0_TX_DFX_LANE1` field list and ends inside the `PSX81_PIF0_LANE6_OVRD2` field list. Most complete groups in between follow a repeated broadcast-plus-lane pattern for lanes 0-7, or a repeated `PSX80`/`PSX81` instance pattern.

## APIs And Data Defined

The exported API surface is macro names of the form:

- `<register>__<field>_MASK`
- `<register>__<field>__SHIFT`

These macros are intended for register read/modify/write code that extracts or inserts a field by applying the mask and shift against a 32-bit MMIO register value. No typed wrapper or inline accessor is defined in this chunk.

Major macro groups visible in this range include:

- `PSX80_PHY0_TX_*`: TX DFX, de-emphasis, test margin/de-emphasis, margin/de-emphasis status, TX control, and TX command-bus globals for broadcast and lanes 0-7. The chunk begins with the tail of `TX_DFX_LANE1` and then contains lanes 2-7 plus subsequent complete TX groups.
- `PSX80_PHY0_HTPLL_ROPLL_*` and `PSX80_PHY0_LCPLL_LCPLL_*`: PLL power-down, control, frequency mode, update, debug, fuse/process, VCO, lock, calibration, ADC, and measurement fields.
- `PSX81_PHY0_COM_COMMON_*`: common PHY fuse, electrical-idle, DFX, nominal margin/de-emphasis, de-emphasis selection, lane power management, adaptation controls, adaptation bypass/debug, lane control, TX/RX test debug, and CDR phase/frequency controls.
- `PSX81_PHY0_RX_*`: RX command-bus, global RX command-bus, RX control, DLL control, RX test registers, electrical-idle debug, adaptation control, FOM calculation, adaptation config bypass enable, debug bypass enable, and adaptation debug fields. These are mostly repeated for broadcast plus lanes 0-7.
- `PSX81_PHY0_TX_*`: TX command-bus control, DFX, de-emphasis, margin/de-emphasis test/status, TX control, and TX command-bus global fields, also repeated for broadcast plus lanes 0-7.
- `PSX81_PHY0_HTPLL_ROPLL_*` and `PSX81_PHY0_LCPLL_LCPLL_*`: matching PLL-related field definitions for the `PSX81` instance.
- `PSX80_PIF0_*` and `PSX81_PIF0_*`: PIF scratch, hardware debug bits, strap fields, global control, TX/RX power and status timing controls, global overrides, BIF command status, command-bus control/global overrides, and per-lane override/override-value fields. `PSX80_PIF0_LANE0` through `LANE7` are complete; `PSX81_PIF0_LANE0` through `LANE5` are complete; `PSX81_PIF0_LANE6_OVRD` is complete and `PSX81_PIF0_LANE6_OVRD2` is partial at the chunk end.

## Control Flow

There is no direct control flow in this line range. The preprocessor makes these constants available to C code that includes this header.

The implied runtime flow is in consuming register-access code outside this chunk:

- Read a BIF/PHY/PIF register address from a companion register-definition header.
- Use a `*_MASK` macro to isolate a field or clear its bit range.
- Use the matching `*__SHIFT` macro to align field values for extraction or insertion.
- Write the updated MMIO value back when configuring PHY/PIF hardware, PLL behavior, command-bus settings, lane overrides, or debug/test modes.

Broadcast register groups imply one control path for all lanes, while `LANE0`-`LANE7` groups allow per-lane control. The header itself does not choose between those paths.

## State And Data Effects

The chunk defines compile-time constants only and has no memory, lock, allocation, or error-reporting state of its own.

The represented hardware state includes:

- TX data-path/test state: observation select/enable, PRBS, loopback-style DFX enable, Gen3 de-emphasis coefficients, margin/de-emphasis selections, margin allocation status, and RX-detect response bits.
- RX data-path/adaptation state: RX power-gating controls, CDR and DLL settings, electrical-idle debug, FOM calculation windows, adaptation bypass/debug values, and per-lane adaptation controls.
- PLL state: power-down overrides, VCO range, loop filter/current settings, fast lock, lock detect, frequency mode, update triggers, calibration status/fail bits, fuse process fields, and measurement/debug outputs.
- PIF state: straps, PLL/power-management votes, TX/RX power-state behavior, PHY status timing, electrical-idle cycling, high-impedance timing, link-speed acknowledgements, RX-detect overrides, ganged-lane overrides, command-bus scheduling, command-bus lane disable bits, per-lane TX/RX power and coefficient override enables/values, and BIF TX/RX PHY/core readiness/status bits.

Any actual state mutation happens only when other driver code uses these constants to program the corresponding registers.

## Dependencies

- These macros depend on the surrounding `bif_5_1_sh_mask.h` namespace and include guard; the chunk is not a standalone compilable header fragment because it starts and ends mid-register-group.
- Consumers need companion register address/offset definitions for the same `PSX80_*` and `PSX81_*` registers, likely from adjacent AMDGPU ASIC register headers in the same BIF 5.1 include directory.
- Consumers typically also depend on AMDGPU register helper macros/functions that combine masks and shifts for MMIO reads/writes. Those helper APIs are not visible in this chunk.
- Correctness depends on pairing each `*_MASK` with its matching `*__SHIFT`; the chunk does not provide type checking or validation that a value fits inside a field.
- The repeated lane definitions assume the hardware register layout is lane-isomorphic for lanes 0-7 and mirrored between selected `PSX80` and `PSX81` PIF groups.

## Risks And Invariants

- Boundary risk: line 28996 omits the earlier `PSX80_PHY0_TX_DFX_LANE1` `obs_en`, `obs_sel`, and `felb_en` mask definitions that precede the chunk. Line 32982 omits the remainder of `PSX81_PIF0_LANE6_OVRD2` fields after `FREQDIV_6`.
- Mask/shift pairs are positional hardware contracts. A wrong literal, mismatched shift, or accidental rename can silently program the wrong register bits.
- Many field names are repeated across broadcast and lane-specific registers. Mechanical edits can easily mix `BROADCAST`, `LANE<n>`, `PSX80`, and `PSX81` names while leaving plausible-looking values.
- Several masks occupy high bits, including full 32-bit status/ready masks and fields ending at bit 31. Consumers must use unsigned arithmetic wide enough for 32-bit MMIO values.
- Per-lane override registers split enable bits (`*_OVRD`) from override values (`*_OVRD2`). Setting a value field without the matching enable bit, or enabling a field with a stale value, can create hardware behavior that is hard to diagnose.
- Status-like fields such as `PllLocked`, `CalDone`, `CalFail`, `TXPHYSTATUS_*`, `RXPHYSTATUS_*`, and `BPHY_CORE_*_RDY_*` should be treated differently from control/override fields by consumers, but this header does not encode read-only/write-only semantics.
- Because this file appears generated from hardware register specifications, manual edits are high risk unless regenerated or checked against the original register database.

## Unresolved Cross-Chunk References

- The beginning of `PSX80_PHY0_TX_DFX_LANE1` is before this chunk, including earlier field masks/shifts for the same register group.
- The remainder of `PSX81_PIF0_LANE6_OVRD2`, and likely `PSX81_PIF0_LANE7` definitions, are after this chunk.
- The companion register address definitions for these mask/shift macros are outside this range.
- The driver code that reads/writes these registers is outside this range, so actual call sites, sequencing requirements, locking, and hardware access ordering cannot be verified from this chunk alone.
- The generated source or hardware register specification that establishes these bit assignments is not visible here.
