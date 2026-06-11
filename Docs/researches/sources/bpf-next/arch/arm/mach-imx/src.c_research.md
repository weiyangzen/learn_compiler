# Research: sources/bpf-next/arch/arm/mach-imx/src.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/src.c`
- SRC driver plus SMP helper backend. It exposes reset-controller operations via `imx_src_reset_module()`, CPU bring-up helpers `imx_enable_cpu()`, `imx_set_cpu_jump()`, and per-CPU argument registers, plus separate init paths for classic SRC and i.MX7 SRC/GPCv2.
- Dependencies: DT mapping, reset-controller core, SMP logical-to-hardware CPU mapping, and GPC power sequencing for i.MX7. Risks/study notes: reset support is only registered for `fsl,imx51-src` in the visible match table; i.MX7 init is separate and stateful through global `gpr_v2`/`gpc_base`; some early-return paths do not show full node cleanup.
