# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_tcon_top.c

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_tcon_top.c`
Purpose: component driver for Allwinner TCON TOP, managing shared display-routing registers and exposing gate clocks to the clock framework.

- Important symbols: `sun8i_tcon_top_set_hdmi_src()` selects HDMI input TCON 2/3 via `TCON_TOP_GATE_SRC_REG`; `sun8i_tcon_top_de_config()` routes DE mixer 0/1 to TCON 0..3 via `TCON_TOP_PORT_SEL_REG`; `sun8i_tcon_top_bind()` allocates state, deasserts reset, enables bus clock, clears routing registers, registers output gates, and installs an OF clock provider.
- Configuration/data: per-compatible `sun8i_tcon_top_quirks` toggles optional `tcon-tv1` and `dsi` clock outputs; exported `sun8i_tcon_top_of_table` is also used by other sun4i DRM code to recognize TCON TOP nodes.
- Dependencies: Linux component framework, reset/clk APIs, DT clock naming (`clock-names`, `clock-output-names`), MMIO `readl/writel`, bitfield helpers.
- Integration role: sits between display engine/TCON users and hardware mux/gate registers; other drivers call exported helpers instead of programming routing directly.
- Risks/study notes: runtime validation is strict on device-node identity and index ranges; register writes are serialized with `reg_lock` because multiple gates share one register; bind path clears registers unconditionally, which is intentional for known bad defaults but may matter when studying boot-time handoff.
