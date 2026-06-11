## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated AMD DCN 4.1.0 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for `DPCSSYS_CR3_LANE1` tail fields and a large `DPCSSYS_CR3_LANE2` block. The file is not executable logic; it is ABI/hardware-interface metadata consumed by AMDGPU display code when composing or decoding MMIO/register values.

Important symbols are consistently named as:

- `REGISTER__FIELD__SHIFT`: bit offset for a field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.
- Register comment markers such as `//DPCSSYS_CR3_LANE2_DIG_ASIC_TX_OVRD_IN_0`.

Visible areas cover PHY/lane control for DisplayPort/HDMI-style high-speed links: TX/RX override inputs and outputs, ASIC lane loopback, power-state controls, power-up timing, DCC DAC control, RX VCO calibration, CDR/DPLL tuning, RX adaptation, status counters, MPHY PWM/termination, analog TX/RX override and status fields, signal detect, slicer, CTLE/VGA/DFE adaptation, and ATB/measurement hooks.

Dependencies are implicit: this header depends on C preprocessor inclusion by AMD display driver code and on matching register address definitions elsewhere. The visible macros use only integer literals with `L` suffixes and do not include functions, structs, enums, or includes in this chunk.

Integration role: these constants provide the bit layout contract between kernel driver code and DCN 4.1.0 display hardware. Callers likely combine masks and shifts with register read/write helpers to program lane power, calibration, equalization, loopback, termination, and status behavior. The `LANE1` and `LANE2` repetition suggests per-lane generated register maps with near-identical field layouts.

Risks:

- Bitfield correctness is critical; a wrong mask or shift can silently program unrelated hardware bits.
- Many fields are marked `RESERVED`, `NC`, or similarly unused; driver code should avoid writing meaningful values into those bits unless hardware documentation requires it.
- Several self-clear controls appear, such as `*_SELF_CLEAR_DISABLE`; misuse can affect register update handshakes.
- The chunk starts mid-file with a stray `L` and ends mid-define, so this view is incomplete and should not be treated as syntactically complete.
- Similar lane/register names differ only by lane number or suffix, making copy/paste mistakes easy.

Study notes: read this as a hardware register schema, not business logic. Group macros by register prefix first, then by functional block: `DIG_ASIC_*` for digital ASIC-facing lane signals, `DIG_TX_PWRCTL_*` and `DIG_RX_PWRCTL_*` for power sequencing, `DIG_RX_VCOCAL_*`/`DIG_RX_CDR_*` for clock recovery, `DIG_RX_ADPTCTL_*` for adaptive equalization, and `DIG_ANA_*`/`ANA_*` for analog PHY controls and status.
