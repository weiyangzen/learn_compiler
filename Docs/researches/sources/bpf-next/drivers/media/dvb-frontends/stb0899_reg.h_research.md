# Research: sources/bpf-next/drivers/media/dvb-frontends/stb0899_reg.h

Source group: `group-002121-a9baa59500c2`
Grouped report: `Docs/researches/groups/group-002121-a9baa59500c2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stb0899_reg.h`
- Purpose: exhaustive register/bitfield map for STB0899 S1 demod, S2 demod, S2 FEC, GPIO, I2C repeater, and DiSEqC blocks.
- Important symbols/config: address constants for every register domain plus `OFFST_`/`WIDTH_` metadata used by field extraction macros; also defines special device selectors `STB0899_S2DEMOD` and `STB0899_S2FEC`.
- Dependencies/integration: foundational header for all STB0899 code; field macros in `stb0899_priv.h` depend on these names matching exactly.
- Risks: this is ABI-critical boilerplate; typos in offsets/widths would silently corrupt bitfield programming. One visible oddity is duplicate/overlapping naming patterns and a few suspicious offset labels, which merit cross-checking against datasheet before modification.
- Study notes: understanding driver behavior usually starts here, because most algorithm code writes raw values through these symbolic fields rather than higher-level abstractions.
