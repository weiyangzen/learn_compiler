# Research: sources/bpf-next/drivers/gpu/drm/ingenic/ingenic-dw-hdmi.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/ingenic/ingenic-dw-hdmi.c`
- Purpose: Ingenic-specific wrapper around generic DW-HDMI for JZ4780.
- Important symbols/config: MPLL/current/PHY tables mirror other vendor wrappers; `ingenic_dw_hdmi_mode_valid()` restricts clocks to `13.5..216 MHz`; `output_port = 1` in `dw_hdmi_plat_data`.
- Dependencies: DW-HDMI core and OF platform probing.
- Integration role: standalone platform driver that instantiates the generic DW-HDMI core with Ingenic tuning data.
- Risks: same hard ceiling mismatch noted in comments: hardware may do more than the driver tables describe.
- Study note: intentionally thin wrapper; unlike `dw_hdmi-imx.c`, it does not participate in a custom DRM component bind path.
