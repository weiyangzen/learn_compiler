# Research: sources/bpf-next/include/linux/platform_data/mfd-mcp-sa11x0.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mfd-mcp-sa11x0.h`
Purpose: SA11x0 MCP MFD platform data. Key symbols: `struct mcp_plat_data { mccr0, mccr1, sclk_rate, codec_pdata }`. Integration role is seeding controller register defaults and passing opaque codec-specific data onward. Risks/study: `codec_pdata` is untyped and relies on out-of-band agreement.
