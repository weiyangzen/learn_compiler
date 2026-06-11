## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register bitfield mask/shift header. It defines `#define` constants for extracting or composing 16-bit hardware register fields, mostly for DisplayPort/PHY-related `DPCSSYS_CR0` blocks. The visible content is macro data only: no functions, structs, includes, or executable logic.

Important symbol families visible:

- `DPCSSYS_CR0_RAWAONLANE2_*`, `DPCSSYS_CR0_RAWAONLANE3_*`, and `DPCSSYS_CR0_RAWAONLANEX_*`: per-lane digital PHY fields for RX adaptation, DFE taps, slicer control, DCC calibration, signal detect, lane mode, TX/RX disable overrides, MPLL disable/status, firmware config, and fast calibration flags.
- `DPCSSYS_CR0_SUPX_DIG_*`: supervisor digital controls for ID code, reference clock override, MPLLA/MPLLB override inputs, HDMI/div clock settings, SSC configuration, ASIC input mirrors, RTUNE configuration/status, and MPLL power control/status/timers.
- `DPCSSYS_CR0_SUPX_ANA_*`: supervisor analog controls for prescaler, RTUNE, bandgap, VREF generation, MPLL A/B analog override/control/test/measurement fields.

Each register field has a consistent pair pattern:

```c
#define REGISTER__FIELD__SHIFT 0x...
#define REGISTER__FIELD_MASK   0x...L
```

Many fields are 16-bit wide (`0xFFFFL`), while others pack multiple subfields into a 16-bit register with reserved masks such as `RESERVED_15_8_MASK`, `RESERVED_15_12_MASK`, etc. The `RAWAONLANE3` and `RAWAONLANEX` sections visibly repeat the same field layout, suggesting lane-specific and generic lane-indexed accessors consume these definitions elsewhere.

Dependencies are implicit: this header is intended to be included by AMDGPU/DCN register access code that already knows register addresses and uses these mask/shift constants with low-level MMIO helpers. It likely pairs with a corresponding register offset header, but that file is not visible in this chunk.

Integration role: the file provides the ABI-level contract between driver source and GPU display hardware registers. Code using these macros can perform read-modify-write operations without hardcoding bit positions. The constants cover calibration, clocking, PLL, signal-detect, power-up timing, and analog tuning paths, so incorrect values can affect display PHY bring-up, link training, HDMI/DP clock generation, or power sequencing.

Risks and caveats:

- This chunk begins mid-definition and ends mid-definition at `DPCSSYS_CR0_SUPX_DIG_RTUNE_RX_STAT__RX_STAT__SHIFT`, so file-level guards, includes, and later fields are unavailable.
- Reserved fields are explicitly masked; driver writes should preserve or zero them according to the hardware programming guide. Blind writes using full-register masks can disturb reserved bits.
- Similar macro names differ only by lane number or `LANEX`; copy/paste mistakes between `LANE2`, `LANE3`, and `LANEX` would compile cleanly but target wrong generated definitions.
- All visible masks are 16-bit-style constants with `L` suffix. Callers must still use appropriately sized register accessors and not assume wider fields from the C type alone.

Study notes: read these macros as hardware metadata, not business logic. Start by grouping names by block: lane RX adaptation/DFE/DCC, supervisor PLL/clock/RTUNE, and analog MPLL/bandgap controls. For any actual behavior, search for uses of representative macros like `DPCSSYS_CR0_SUPX_DIG_RTUNE_CONFIG__FAST_RTUNE_MASK`, `DPCSSYS_CR0_RAWAONLANE3_DIG_FAST_FLAGS_2__FAST_RX_DCC_CAL_MASK`, or `DPCSSYS_CR0_SUPX_DIG_MPLLA_MPLL_PWR_CTL_STAT__MPLL_LOCK_MASK` in driver code.
