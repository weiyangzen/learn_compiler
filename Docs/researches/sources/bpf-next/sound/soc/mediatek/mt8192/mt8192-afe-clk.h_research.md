# Research: sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-clk.h

Source group: `group-004371-27ea7cf99c5b`
Grouped report: `Docs/researches/groups/group-004371-27ea7cf99c5b_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-clk.h`
- Header defines the MT8192 audio clock/register ABI for this driver subset: raw register offsets, bitfield macros, clock ID enum, APLL names, and exported clock helper prototypes.
- Important configuration: `CLK_*` enum indices must stay aligned with `aud_clks[]` in `mt8192-afe-clk.c`; `APLL1_W_NAME`/`APLL2_W_NAME` are string keys used in DAPM conditional routing.
- Dependencies: consumed by the clock implementation and by DAI files that need clock IDs or helper APIs.
- Integration role: this is the shared contract between the clock backend and DAI/platform code.
- Risks: visible macro inconsistencies exist in `CLK_AUDDIV_4` masks, where `APLL12_CK_DIV8_MASK_SFT` and `APLL12_CK_DIV9_MASK_SFT` are both defined as `(0xff << 0)` despite shifts 8 and 16; if used directly, those macros would target the wrong bitfields.
- Study note: many low-level divider macros are marked as effectively legacy by the comment near `mt8192_mck_enable()` in the header.
