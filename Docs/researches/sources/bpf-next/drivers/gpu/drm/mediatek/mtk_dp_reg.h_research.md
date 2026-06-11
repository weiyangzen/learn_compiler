# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dp_reg.h

Source group: `group-001705-61e3fcd95945`
Grouped report: `Docs/researches/groups/group-001705-61e3fcd95945_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dp_reg.h`
- Purpose: register-offset and bitfield header for the DP/eDP driver, covering PHY, TOP, encoder, transport, and AUX blocks.
- Important symbols/config: register groups are laid out by block offset (`0x0`, `0x2000`, `0x3000`, `0x3200`, `0x3400`, `0x3600`); the header also carries SoC-specific audio divider encodings (`MT8195_*`, `MT8188_*`) and interrupt/status masks used by HPD and AUX code.
- Dependencies/integration: used exclusively by `mtk_dp.c` to keep register programming readable and to express packed fields via masks instead of magic numbers.
- Risks: this is a raw macro layer with overlapping variant-specific meanings, so using the wrong constant for a given SoC or block silently misprograms hardware; there is no type safety around block/field pairing.
- Study notes: grouping the macros by block is essential when tracing behavior; AUX and TRANS sections are especially important for link bring-up and debugging.
