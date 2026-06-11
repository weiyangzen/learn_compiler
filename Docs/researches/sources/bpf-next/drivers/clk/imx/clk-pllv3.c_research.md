# Research: sources/bpf-next/drivers/clk/imx/clk-pllv3.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-pllv3.c`
- Purpose: broad PLLv3 family helper supporting multiple subtypes: SYS, USB, AV, ENET, VF610, and IMX7-specific variants.
- Important symbols: subtype-dependent ops tables (`clk_pllv3_ops`, `_sys_ops`, `_av_ops`, `_vf610_ops`, `_enet_ops`), struct `clk_pllv3`, and constructor `imx_clk_hw_pllv3()`.
- Dependencies: polling for lock, numerator/denominator registers, subtype-specific power bits and offset differences, exported symbol `imx_clk_hw_pllv3`.
- Integration role: central PLL backend used by several i.MX SoC clock drivers, including RT and ULP families shown elsewhere.
- Risks/study notes: subtype switch in constructor is the key study point; rate models differ substantially across subtypes, especially fractional AV/VF610 cases; ENET subtype returns fixed reference rates rather than reading multiplier state.
