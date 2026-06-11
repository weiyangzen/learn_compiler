# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6765-mm.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6765-mm.c`
MT6765 multimedia provider with one gate bank covering MDP, DISP, SMI, DSI, and image-download related blocks. It depends on both `mm_ck` and `f_f26m_ck` parents and integrates via the generic simple probe path; study note: it mixes display and image-transfer clocks in one bank, so runtime failures can cut across subsystem boundaries.
