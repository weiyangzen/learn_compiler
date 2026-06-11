# Research: sources/bpf-next/include/dt-bindings/clock/axis,artpec8-clk.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/axis,artpec8-clk.h`
Purpose: ARTPEC-8 DT binding constants organized by CMU block. Important symbols: `CMU_CMU` shared PLL/distribution outputs, per-domain `MOUT`/`DOUT` clocks, and `GOUT` gate endpoints for `CPUCL`, `FSYS`, `IMEM`, and `PERI`. Dependencies/integration: consumed by per-CMU clock-controller nodes; numbering is local to each CMU subsection rather than global across the file. Risks/study notes: repeated small integer ranges across CMUs mean the section context matters, and names encode hardware topology (`MOUT`/`DOUT`/`GOUT`) rather than just consumer-facing clocks.
