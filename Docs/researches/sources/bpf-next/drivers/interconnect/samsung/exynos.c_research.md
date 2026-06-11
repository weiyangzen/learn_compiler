# Research: sources/bpf-next/drivers/interconnect/samsung/exynos.c

Source group: `group-002045-fa7e24f9b43d`
Grouped report: `Docs/researches/groups/group-002045-fa7e24f9b43d_research.md`

## `sources/bpf-next/drivers/interconnect/samsung/exynos.c`
- Purpose: generic Exynos interconnect provider that models one ICC node per provider and translates bandwidth requests into PM QoS minimum-frequency votes on the parent bus device.
- Important symbols/configuration: `struct exynos_icc_priv` stores provider state, one `icc_node`, one `dev_pm_qos_request`, and `bus_clk_ratio`; `EXYNOS_ICC_DEFAULT_BUS_CLK_RATIO` defaults conversion to 8; `exynos_icc_get_parent()` optionally resolves a parent interconnect endpoint from DT `interconnects`; `exynos_generic_icc_set()` converts aggregated bandwidth to frequencies for both src/dst and updates PM QoS; `exynos_generic_icc_xlate()` only accepts phandles pointing at `priv->dev->parent->of_node`; probe sets `provider->inter_set = true`, creates a single node named from the parent OF node, optionally links it to a parent ICC node, then registers the provider.
- Dependencies: ICC core/provider APIs, OF phandles, platform bus, PM QoS, and DT property `samsung,data-clock-ratio`.
- Integration role: acts as a bridge between the generic interconnect framework and Exynos bus/devfreq-style frequency control.
- Risks: bandwidth-to-frequency conversion is coarse integer division by `bus_clk_ratio`; bad DT ratios can under/over-vote. The `set()` path updates source QoS before destination QoS, so a destination failure leaves asymmetric state until the next update. The xlate function hard-rejects unexpected OF nodes.
- Study notes: the core design is intentionally simple: one provider node per platform device, optional parent link, PM QoS as the only actuation path.
