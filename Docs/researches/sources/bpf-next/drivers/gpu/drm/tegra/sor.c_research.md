# Research: sources/bpf-next/drivers/gpu/drm/tegra/sor.c

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/sor.c`
- Purpose: main Tegra SOR (Serial Output Resource) DRM driver for HDMI/DP/eDP transport blocks, including SoC capability tables, mode programming, link training, HDMI 2.0/SCDC, audio handoff, debugfs, runtime PM, and platform probe/remove.
- Important symbols:
  - Data/config: `tegra_sor`, `tegra_sor_soc`, `tegra_sor_regs`, `tegra_sor_state`, `tegra_sor_config`, `tegra_sor_hdmi_settings`.
  - DP path: `tegra_sor_dp_link_apply_training()`, `tegra_sor_dp_link_configure()`, `tegra_sor_compute_config()`, `tegra_sor_apply_config()`.
  - HDMI path: `tegra_sor_hdmi_enable()`, `tegra_sor_hdmi_setup_avi_infoframe()`, SCDC helpers, HDMI audio helpers.
  - Lifecycle: `tegra_sor_probe()`, `tegra_sor_init()/exit()`, runtime suspend/resume, `tegra_sor_attach()/detach()/power_up()/power_down()`.
  - SoC tables: `tegra124_sor`, `tegra132_sor`, `tegra210_sor`, `tegra210_sor1`, `tegra186_sor`, `tegra194_sor`.
- Dependencies: Linux clk/reset/regulator/PM/device-tree APIs; Tegra host1x and display controller helpers (`dc.h`, `dp.h`, `drm.h`, `hda.h`); DRM connector/encoder helpers, DP AUX/link helpers, SCDC, EDID/ELD, debugfs, panel API; register definitions from `sor.h`; tracing from `trace.h`.
- Integration role:
  - Bridges Tegra display heads to external links and panels.
  - Chooses HDMI vs DP ops from DT topology (`nvidia,dpaux`, `nvidia,panel`) and SoC feature flags.
  - Uses DP AUX for link probing/training and HDMI IRQ/audio scratch registers for HDA coordination.
  - Exposes debugfs `crc` and `regs` for live inspection.
- Risks:
  - Hardware sequencing is timing-sensitive and full of polling loops and fixed delays; failures mostly surface as `-ETIMEDOUT`.
  - Many `XXX`/`TODO` comments and undocumented “not in TRM” programming steps indicate incomplete hardware-model certainty.
  - HDMI tuning is table-driven and partly compile-time-selected (`#if 1`); bad tables can silently destabilize signal integrity.
  - `tegra_sor_mode_set()` explicitly notes register/timing programming may not match definitions.
  - DP/HDMI flows clamp or force computed values (`watermark`, TU parameters), so edge modes may work through heuristics rather than strict derivation.
- Study notes:
  - Read in layers: SoC tables first, then probe/init, then HDMI enable/disable path, then DP enable/disable path.
  - `lane_map`, XBAR config, and per-SoC `regs` offsets are the key hardware abstraction points.
  - The local `clk_pad` implementation exists only for Tegra210-and-earlier fallback; later SoCs expect BPMP-provided clocks.
