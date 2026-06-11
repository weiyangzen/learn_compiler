# Research: sources/bpf-next/sound/soc/sunxi/sun8i-adda-pr-regmap.h

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/sunxi/sun8i-adda-pr-regmap.h`
- Purpose: Public declaration for the analog PR regmap initializer shared across Sun8i codec code.
- Key symbols/config: Exposes `sun8i_adda_pr_regmap_init(struct device *dev, void __iomem *base)`.
- Integration/risks/study notes: Very small ABI surface; any change to the regmap access semantics must stay compatible with callers that treat the returned `regmap` like a normal byte-wide register bank.
