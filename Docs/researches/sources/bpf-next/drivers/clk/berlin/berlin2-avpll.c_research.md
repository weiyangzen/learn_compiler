# Research: sources/bpf-next/drivers/clk/berlin/berlin2-avpll.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/berlin/berlin2-avpll.c`
- Purpose: Berlin2 AVPLL implementation covering VCO clocks and per-channel derived clocks, including several SoC quirks.
- Important symbols/configuration: register/bit definitions for AVPLL control space, `struct berlin2_avpll_vco`, `struct berlin2_avpll_channel`, VCO ops (`*_is_enabled`, `*_recalc_rate`), channel rate calculation using `SYNC1/SYNC2` plus HDMI/AV1/AV2/AV3 divider stages, and quirk flags `BERLIN2_AVPLL_BIT_QUIRK` / `BERLIN2_AVPLL_SCRAMBLE_QUIRK`.
- Dependencies: CCF/MMIO/DT allocation helpers and the public declarations in `berlin2-avpll.h`.
- Integration role: reusable primitive used by `bg2.c` for registering AVPLL VCOs and the 8 channels behind each.
- Risks: many register layouts are special-cased by comments and flags; channel 8 bypasses some divider logic; divisor tables include repeated values (`div_av1`) and non-obvious semantics, so hardware docs or BSP comparison matter for validation.
- Study notes: the large header comment is essential. Study VCO and channel logic separately; the channel path is effectively a fixed-function divider pipeline with quirks.
