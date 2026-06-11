# Research: sources/bpf-next/sound/soc/codecs/inno_rk3036.h

Source group: `group-004288-e21ad405429a`
Grouped report: `Docs/researches/groups/group-004288-e21ad405429a_research.md`

## `sources/bpf-next/sound/soc/codecs/inno_rk3036.h`
- **Purpose:** Shared RK3036 codec register/bitfield header.
- **Important symbols/config:** Defines register offsets `INNO_R00`..`INNO_R10`, field masks/shifts for bus format, DAC word length/frame length, DAC/headphone enables, anti-pop fields, gain range constants, and charge-current presets.
- **Dependencies:** Consumed by `inno_rk3036.c`; no standalone logic.
- **Integration role:** Encodes the MMIO ABI for the RK3036 codec block and its analog control bits.
- **Risks:** Some macro names preserve hardware/doc spelling quirks such as `ANITPOP`; consumers must use the provided constants rather than assume normalized naming. Comments note headphone gain up to `6db`, but the driver’s user-visible volume range stops at `0db`.
- **Study notes:** `INNO_R10_MAX_CUR` is a composite convenience macro used during bias transitions.
