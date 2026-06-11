# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun20i-d1-r.h

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun20i-d1-r.h`
Small ID-mapping header for the D1 R-domain CCU. It imports clock/reset dt-bindings, defines one local alias `CLK_R_APB0`, and sets `CLK_NUMBER` from the last exported clock ID.

Its integration role is to reconcile dt-binding numbering with the local `clk_hw_onecell_data` indices used in `ccu-sun20i-d1-r.c`. Risk is index drift: if dt-binding headers change and `CLK_NUMBER` or the local alias does not, the exported onecell table can become sparse or mismatched. Study note: the header exists mostly to bridge numbering gaps rather than describe hardware.
