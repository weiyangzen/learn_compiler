# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi_host.c

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi_host.c`
- Purpose: full DSI controller implementation: version probing, DT parsing, clock/regulator/IRQ setup, MIPI DSI host registration, transfer engine, timing programming, DSC handling, power sequencing, error handling, snapshots, and test-pattern generation.
- Important symbols/configuration: `struct msm_dsi_host` is the main state object; `dsi_get_config()` combines runtime register probing with `msm_dsi_cfg_get()`; `dsi_ctrl_enable()`, `dsi_timing_setup()`, and `msm_dsi_host_power_on()` program the controller; command I/O flows through `msm_dsi_host_xfer_prepare()`, `dsi_cmds2buf_tx()`, `msm_dsi_host_cmd_rx()`, and DMA-trigger helpers.
- Dependencies/integration: depends on config tables from `dsi_cfg.c`, manager callbacks for synchronized/bonded transfers, PHY APIs for mode/reset/clock requests, OPP and clk/regulator frameworks, DRM DSC helpers, and DT graph parsing for lane maps and TE source.
- Risks: this file mixes several hardware generations and modes. Sensitive areas include register-shift detection, multi-stage long-read RX assembly, DSC timing adjustment, bonded-DSI clock math, and error IRQ recovery via workqueue reset. Power sequencing spans regulators, runtime PM, pinctrl, and clocks; partial failures have dedicated unwind paths.
- Study notes: good reading order is `msm_dsi_host_init()` -> `dsi_get_config()` -> DT/clock setup -> power-on path -> transfer path. The DSC/wide-bus logic is split across mode validation, pixel/byte clock math, `dsi_ctrl_enable()`, and `dsi_timing_setup()`.
