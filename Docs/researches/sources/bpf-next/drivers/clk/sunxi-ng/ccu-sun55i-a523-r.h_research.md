# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun55i-a523-r.h

Source group: `group-001187-bb28a9e67cbe`
Grouped report: `Docs/researches/groups/group-001187-bb28a9e67cbe_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun55i-a523-r.h`
Minimal header that just imports the A523 R-CCU dt-binding headers and defines `CLK_NUMBER` from `CLK_BUS_R_CPUCFG + 1`. Its only real role is sizing the onecell table used by the companion C file. Study note: because it adds no local aliases, any binding-side renumbering immediately changes the driver’s exported array contract.
