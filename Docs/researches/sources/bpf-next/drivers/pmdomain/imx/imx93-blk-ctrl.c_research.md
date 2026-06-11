# Research: sources/bpf-next/drivers/pmdomain/imx/imx93-blk-ctrl.c

Source group: `group-003095-1a12753607f5`
Grouped report: `Docs/researches/groups/group-003095-1a12753607f5_research.md`

## `sources/bpf-next/drivers/pmdomain/imx/imx93-blk-ctrl.c`
- **Purpose:** i.MX91/i.MX93 block-controller provider that exposes subdomains and programs QoS priority registers during power-on.
- **Important symbols/configuration:** `struct imx93_blk_ctrl_domain_data` carries local clock/reset masks plus up to four QoS register descriptions; `imx93_blk_ctrl_set_qos()` writes default/config priorities; `imx93_blk_ctrl_power_on/off()` gate local and bus clocks, use runtime PM on the blk-ctrl device itself, and toggle reset/clock bits. `skip_mask` in `struct imx93_blk_ctrl_data` suppresses unsupported domains on i.MX91.
- **Dependencies:** Regmap access tables constrain visible registers; uses bulk clocks, runtime PM, OF onecell provider helpers, and `devm_add_action_or_reset()` for cleanup.
- **Integration role:** This is the subdomain provider for media block controllers on i.MX91/93. Unlike the i.MX8M blk-ctrl drivers, it does not attach to named upstream genpds; it powers the parent blk-ctrl device via runtime PM.
- **Risks:** QoS programming is silently part of power-on semantics, so PM failures may manifest as bandwidth/priority issues rather than domain on/off failures. `skip_mask` means one DT-compatible reuses the same domain table with holes; consumers must match the SoC-specific domain availability.
- **Study notes:** The cleanup strategy is simpler than earlier i.MX blk-ctrl files because it leans on devm actions. The QoS arrays are the main SoC-specific payload worth tracking.
