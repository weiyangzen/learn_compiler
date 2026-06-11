# Research: sources/bpf-next/drivers/pmdomain/imx/imx8m-blk-ctrl.c

Source group: `group-003095-1a12753607f5`
Grouped report: `Docs/researches/groups/group-003095-1a12753607f5_research.md`

## `sources/bpf-next/drivers/pmdomain/imx/imx8m-blk-ctrl.c`
- **Purpose:** Secondary PM-domain provider for i.MX8M block controllers (VPU, display, media sub-blocks). It models finer-grained subdomains above upstream GPC domains, with reset/clock and optional interconnect programming.
- **Important symbols/configuration:** `struct imx8m_blk_ctrl_domain_data` describes names, local clocks, ICC paths, upstream GPC domain name, reset/clock masks, and optional MIPI PHY reset bit. `imx8m_blk_ctrl_power_on/off()` sequence local reset/clock registers and use runtime PM on both the bus domain and the upstream GPC domain. SoC-specific notifier callbacks (`imx8mm_vpu_power_notifier`, `imx8mm_disp_power_notifier`, etc.) patch hardware quirks during bus-domain on/off notifications.
- **Dependencies:** Genpd core APIs, `dev_pm_domain_attach_by_name()`, bulk clocks, ICC, regmap MMIO, OF provider-onecell registration, runtime PM.
- **Integration role:** Creates onecell providers under blk-ctrl nodes. Each exported subdomain depends on an upstream GPC domain, but the relationship is handled manually via runtime PM rather than strict genpd parent links because sequencing requirements do not fit the generic hierarchy.
- **Risks:** Manual nesting of block-controller genpd with upstream GPC genpd required a custom lockdep class; that is a strong signal that ordering is subtle. Error paths must detach both bus and per-domain power devices. Notifier-based hardware workarounds are easy to break because they depend on exact genpd notification timing.
- **Study notes:** The main abstraction is “local block-reset domain backed by a larger GPC domain.” Read the generic probe/power code first, then the SoC-specific domain tables and notifier quirks.
