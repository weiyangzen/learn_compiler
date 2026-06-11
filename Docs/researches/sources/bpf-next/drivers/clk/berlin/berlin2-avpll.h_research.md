# Research: sources/bpf-next/drivers/clk/berlin/berlin2-avpll.h

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/berlin/berlin2-avpll.h`
- Purpose: public flags and registration prototypes for Berlin2 AVPLL clocks.
- Important symbols/configuration: `BERLIN2_AVPLL_BIT_QUIRK`, `BERLIN2_AVPLL_SCRAMBLE_QUIRK`, and the two registration functions for VCOs and channels.
- Dependencies: expects Linux `BIT()` and types from including C files; this header itself is minimal.
- Integration role: shared interface consumed by `bg2.c` and implemented by `berlin2-avpll.c`.
- Risks: no internal validation here; callers must pass valid base addresses/indexes/flags.
- Study notes: this header’s main value is naming the two quirks that explain several branches in `berlin2-avpll.c` and `bg2.c`.
