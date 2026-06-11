# Research: sources/bpf-next/sound/soc/ti/davinci-mcasp.h

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/ti/davinci-mcasp.h`
- Purpose: Register definitions, bitfields, pin indices, op-mode clock IDs, and divider IDs for McASP.
- Important symbols: register offsets for control, format, TDM, serializer, DIT, buffer, and AFIFO blocks; bit macros like `TX_ASYNC`, `AFSXE`, `AHCLKXE`, `XUNDRN`, `ROVRN`; clock source IDs `MCASP_CLK_HCLK_*`; divider IDs `MCASP_CLKDIV_*`.
- Dependencies: consumed extensively by `davinci-mcasp.c`.
- Integration role: Hardware ABI contract for McASP register programming and machine-driver clock configuration.
- Risks: several field macros accept raw values with minimal guarding; callers must know whether values are pre-shifted or literal.
- Study notes: op-mode-specific constants show how the driver separates AUXCLK/HCLK and BCLK/FS-ratio programming, including TX-only/RX-only variants for async mode.
