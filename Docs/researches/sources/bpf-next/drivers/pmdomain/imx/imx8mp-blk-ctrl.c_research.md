# Research: sources/bpf-next/drivers/pmdomain/imx/imx8mp-blk-ctrl.c

Source group: `group-003095-1a12753607f5`
Grouped report: `Docs/researches/groups/group-003095-1a12753607f5_research.md`

## `sources/bpf-next/drivers/pmdomain/imx/imx8mp-blk-ctrl.c`
- **Purpose:** Similar to `imx8m-blk-ctrl.c`, but specialized for i.MX8MP HSIO and HDMI block controllers and their extra register semantics.
- **Important symbols/configuration:** `struct imx8mp_blk_ctrl` adds function pointers for block-specific `power_on/power_off`; `struct imx8mp_blk_ctrl_domain_data` includes flags propagated into genpd. HSIO adds a custom clock provider (`clk_hsio_pll_*`) and GPR register programming; HDMI has large switch-based register programming helpers and a notifier that resets bus-facing state on power-up. `imx8mp_blk_ctrl_gpc_notifier()` rejects upstream `PRE_OFF` if the blk-ctrl subdomain is still on.
- **Dependencies:** Same genpd/runtime-PM/regmap/ICC/clock stack as the generic i.MX8M blk-ctrl driver, plus clock-provider registration for HSIO PLL.
- **Integration role:** Exposes onecell providers for HSIO and HDMI blk-ctrl nodes; also guards upstream GPC domains with per-domain notifiers so the parent cannot shut off while a local blk-ctrl domain remains active.
- **Risks:** The parent-domain notifier returning `NOTIFY_BAD` makes shutdown ordering observable and failure-prone if users mis-sequence domains. HDMI state is not self-clearing on parent power loss, so the notifier explicitly reinitializes reset/clock state; missing that would cause stale hardware state across cycles.
- **Study notes:** There are two layers of custom logic here: generic blk-ctrl subdomain sequencing, and per-block register choreography via function pointers. The HSIO PLL path is also an OF clock-provider side effect, not just PM-domain registration.
