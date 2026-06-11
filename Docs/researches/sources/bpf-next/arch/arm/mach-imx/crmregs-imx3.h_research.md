# Research: sources/bpf-next/arch/arm/mach-imx/crmregs-imx3.h

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/crmregs-imx3.h`
- Purpose: dense register/bitfield header for i.MX3 CCM/CRM blocks.
- Important symbols: many `MXC_CCM_*` offsets and bit masks, exported `mx3_ccm_base`, clock constants `CKIH_CLK_FREQ`, `CKIL_CLK_FREQ`.
- Dependencies/integration/risk: used by `mm-imx3.c` and likely PM/clock code elsewhere; it is effectively register ABI documentation and worth consulting before changing any i.MX3 low-power path.
