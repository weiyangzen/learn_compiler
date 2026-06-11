# Research: sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_g450.c

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_g450.c`
Implements G450/G550 secondary-output support, mainly TV-out control and DVI clock setup, through a `matrox_altout` instance (`matroxfb_g450_altout`, `matroxfb_g450_dvi`) registered by `matroxfb_g450_connect()`. Key visible pieces are V4L2-style control tables in `g450_controls`, CVE2 DAC register helpers (`cve2_get_reg`, `cve2_set_reg`, `cve2_set_reg10`), timing synthesis in `computeRegs()`, and PAL/NTSC register templates in `cve2_init_TVdata()`; it depends on Matrox core structs, DAC helpers, PLL helpers, `do_div`, and `matroxfb_base` output plumbing. Risks/study notes: logic is register- and constant-heavy, assumes control IDs stay sorted for `get_ctrl_id()`, and timing/PLL math uses truncating integer arithmetic with several undocumented hardware adjustments.
