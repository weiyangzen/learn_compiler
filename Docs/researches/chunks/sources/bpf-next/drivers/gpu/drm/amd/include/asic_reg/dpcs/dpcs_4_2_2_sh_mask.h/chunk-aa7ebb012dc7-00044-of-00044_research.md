## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for DPCS 4.2.2. It defines `#define` constants for register field shifts and masks, mostly for `DPCSSYS_CR4_*` lane, PCS, PMA, FSM, IRQ, TX, and RX control/status registers. The visible content contains no functions, structs, includes, or executable logic.

Important symbol pattern:

- `...__FIELD__SHIFT`: bit offset for a register field.
- `...__FIELD_MASK`: bit mask for that field.
- Masks are mostly 16-bit-wide register fields using `0x0000FFFFL`-style constants, though the final `RDPCSPIPE*_RDPCSPIPE_PHY_CNTL6` masks use bits `0x00010000L` through `0x00040000L`.

Major register groups visible:

- `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_TX_*`: TX PCS override/input/output control, including reset/request, power state, width, rate, MPLL selection/enables, detect-RX request, beacon, async, loopback, and data-enable overrides.
- `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_*`: RX PCS override/input/output control, including rate/width/pstate, adaptation controls, VCO/reference load overrides, equalization fields, LOS threshold, RX valid, TX pre/main/post direction feedback, lane number, and RX adaptation FOM/ACK.
- `DPCSSYS_CR4_RAWLANEX_DIG_FSM_*`: firmware/state-machine control and monitoring fields, including jump/override/break controls, memory address monitor, status monitor, fast calibration/adaptation flags, lock bits, OCLA enables, DCC status, MPLL/RCAL status, and RX IQ phase offset.
- `DPCSSYS_CR4_RAWLANEX_DIG_IRQ_CTL_*`: interrupt status, clear, and mask registers for RX/TX reset/request, rate, pstate, adaptation request/disable, lane mode, phase-2 calibration, loopback, and DCC-on-demand events.
- `DPCSSYS_CR4_RAWLANEX_DIG_PMA_XF_*`: PMA/PCS boundary override and status fields for lane MPLL enable, supervisor state, TX/RX PMA request/reset/data enable, RTUNE, MPHY PWM/async controls, and RX adaptation phase-map override.
- `DPCSSYS_CR4_RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: local TX/RX control knobs such as FSM enables, RX detect allowances, clock selection, LOS mask count, data-enable override timing, and continuous adaptation/off-cancel status.
- `DPCSSYS_CR4_RAWMEM_DIG_ROM/RAM_*`: raw 16-bit `DATA` fields.
- `RDPCSPIPE0/1_RDPCSPIPE_PHY_CNTL6_*`: special-case DPALT fields for two RDPCSPIPE instances.

Dependencies and integration role:

- This header is meant to be consumed by AMD DRM display/PHY code that performs register reads, writes, and read-modify-write operations using named masks and shifts.
- The file likely pairs with an address-definition header for the same ASIC block; this chunk only provides bit layout metadata, not register addresses.
- The constants form an ABI-adjacent hardware contract: driver code depends on these exact bit positions to program link training, PHY calibration, low-power state transitions, loopback/test controls, and interrupt handling.

Risks and caveats:

- Many registers expose override enables next to override values. Setting value bits without the matching enable bit, or leaving an enable asserted accidentally, can change hardware behavior in hard-to-debug ways.
- Reserved masks are defined explicitly. Callers should preserve reserved bits during writes unless hardware documentation says otherwise.
- The visible `TODO` says: `verify this still applies to DCN315`; the following RDPCSPIPE hack notes only two instances. That is a clear maintenance risk if this header is reused across DCN variants.
- The chunk begins mid-definition with `RESERVED_15_8__SHIFT`, so the surrounding register context for that first symbol is unavailable here.
- No type safety exists: these are raw macros, so invalid field values can silently overflow into neighboring fields unless callers mask/shift carefully.

Study notes:

- Read symbols by register prefix first, then field suffix. For example, `DPCSSYS_CR4_RAWLANEX_DIG_PCS_XF_RX_OVRD_IN_1__RX_LOS_THRSHLD_OVRD_VAL_MASK` identifies the RX PCS override register variant and the LOS threshold override value bits.
- Multi-bit fields can be identified by masks wider than one bit, such as `RATE`, `WIDTH`, `PSTATE`, `VCO_LD_VAL`, `REF_LD_VAL`, EQ gains/taps, and wait/count fields.
- Single-bit status/control fields dominate this chunk and usually end in names like `*_EN`, `*_ACK`, `*_REQ`, `*_DONE`, `*_IRQ`, `*_CLR`, or `*_MSK`.
- For write helpers, the expected pattern is typically `(value << SHIFT) & MASK`, combined with preserved existing register contents.
