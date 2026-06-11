# Research: sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-afe-clk.h

Source group: `group-004374-c83337696490`
Grouped report: `Docs/researches/groups/group-004374-c83337696490_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-afe-clk.h`
- Purpose: public prototype header for MT8365 clock/power helper routines.
- Important symbols/configuration: declares APIs for clock init, simple rate/parent setters, top clock gate refcounting, main AFE clock sequencing, EMI hooks, AFE-on toggling, and APLL tuner/associated configuration.
- Dependencies: forward-declares `struct mtk_base_afe` and `struct clk`; consumers must include this header plus the common private definitions separately.
- Integration role: thin interface boundary used by the PCM core and DAI files so they do not reach into clock implementation internals.
- Risks: header guard name `_MT8365_AFE_UTILS_H_` does not match filename but is harmless. Long prototypes are formatted densely, which slightly hurts scanability but not semantics.
- Study notes: the API split mirrors the implementation layers in `mt8365-afe-clk.c`: generic clock ops, top-gate ops, main-clock ops, then APLL-specific ops.
