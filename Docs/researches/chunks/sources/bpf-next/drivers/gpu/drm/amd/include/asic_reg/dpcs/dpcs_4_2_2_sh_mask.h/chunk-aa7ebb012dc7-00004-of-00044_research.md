## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for DPCS 4.2.2. It contains only C preprocessor `#define` constants mapping hardware register fields to bit shifts and masks. The visible slice starts mid-definition for lane 0 receive-stat match control and ends mid-prefix at `DPCSSYS_CR0_LANE1_`, so this is a partial view of a much larger register definition file.

Important symbols are the `DPCSSYS_CR0_LANE0_*` and `DPCSSYS_CR0_LANE1_*` macros. Each register field generally has paired symbols:

- `...__FIELD__SHIFT`: bit offset within a 16-bit register-style value.
- `...__FIELD_MASK`: bit mask, usually suffixed with `L`.

The chunk covers lane 0 tail definitions and a broad set of lane 1 fields. Major visible register groups include:

- RX statistics and pattern matching: `DIG_RX_STAT_*`, sample counters, status counters, match control, stop/control bits.
- ASIC override inputs/outputs: `DIG_ASIC_TX_OVRD_*`, `DIG_ASIC_RX_OVRD_*`, lane loopback, reset, power state, rate, width, invert, low-power detect, async data, and handshake/status override fields.
- TX power control: `DIG_TX_PWRCTL_TX_PSTATE_*`, power-up timing, DCC DAC bank/address/data/control/ack fields.
- RX power, VCO, CDR, and adaptation: `DIG_RX_PWRCTL_*`, `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, `DIG_RX_ADPTCTL_*`.
- Analog TX/RX override and status: `DIG_ANA_TX_*`, `DIG_ANA_RX_*`, `ANA_TX_*`, signal detect, scope, slicer, DAC, IQ phase, termination, calibration, and alternate test bus fields.
- MPHY-related RX PWM/termination controls: `DIG_MPHY_RX_*`.

There are no functions, types, includes, or runtime logic in the visible chunk. The dependency is one-way: driver implementation code can include this header to compose or extract register values using these constants. The file likely integrates with AMD DRM register access helpers that expect `_SHIFT` and `_MASK` naming conventions, but this chunk itself does not show those helpers.

The integration role is ABI/binary-tooling relevant because these constants encode the software contract with GPU hardware registers. Incorrect masks or shifts would cause writes to affect the wrong hardware bits, potentially breaking display PHY bring-up, lane training, power sequencing, RX adaptation, loopback/test modes, or calibration/status reads.

Risks and study notes:

- Treat these definitions as hardware-source-of-truth data, not hand-authored policy logic.
- Many fields are 16-bit-wide register layouts with reserved bits explicitly named; callers should preserve reserved bits unless the surrounding register protocol says otherwise.
- Override-enable fields are common and paired with data fields, so code must set both value and corresponding `*_OVRD_EN`/`*_OVRD_EN_MASK` bits when forcing hardware behavior.
- Lane 1 largely repeats lane 0 naming patterns, but field groups are not guaranteed identical; avoid assuming lane symmetry without comparing exact macros.
- Several fields have self-clearing clock/update controls, reset controls, calibration enables, and status bits; write ordering and polling behavior would need to be studied in the consuming code, not inferred from this header alone.
- The chunk boundary is incomplete at both ends, so header guards, register address definitions, lane 0 earlier fields, and lane 1 continuation are not visible here.
