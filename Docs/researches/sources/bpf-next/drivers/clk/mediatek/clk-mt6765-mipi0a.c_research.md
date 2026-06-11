# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6765-mipi0a.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6765-mipi0a.c`
Very small MT6765 MIPI CSI gate provider using `no_setclr_inv` semantics on register `0x80` for one clock, `mipi0a_csr_0a`. Its main role is exposing a camera PHY-side gate from a standalone provider; risk is that single-bit inverse semantics are easy to misread during bring-up.
