# Research: sources/bpf-next/include/dt-bindings/clock/axis,artpec9-clk.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/axis,artpec9-clk.h`
Purpose: ARTPEC-9 clock-controller ABI, again partitioned by CMU block. Important symbols: updated shared CMU distribution, split `FSYS0`/`FSYS1`, dual-PLL `CPUCL`, `IMEM` CA5 clocks, and `PERI` I3C/UART/SPI gates. Dependencies/integration: used by ARTPEC-9 DTS clock-controller subnodes with per-domain ID spaces. Risks/study notes: very similar structure to ARTPEC-8 but not numerically compatible; repeated local numbering and long `GOUT_*_IPCLKPORT_*` names imply a close mapping to hardware register fanout.
