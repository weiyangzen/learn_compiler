# Research: sources/bpf-next/arch/arm/mach-imx/pm-imx27.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/pm-imx27.c`
- i.MX27 suspend path. On `PM_SUSPEND_MEM` it maps the CCM node, clears `MPEN`/`SPEN` in `CSCR` to disable MPLL/SPLL, and executes WFI.
- Dependencies are DT lookup of `"fsl,imx27-ccm"` and `imx_readl/imx_writel`. Risks/study notes: the visible code remaps CCM during suspend entry and does not show a matching `iounmap()`/`of_node_put()`, so lifetime cleanup is not obvious here.
