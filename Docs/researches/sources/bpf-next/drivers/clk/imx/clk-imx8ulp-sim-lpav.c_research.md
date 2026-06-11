# Research: sources/bpf-next/drivers/clk/imx/clk-imx8ulp-sim-lpav.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx8ulp-sim-lpav.c`
- Purpose: LPAV SIM driver for i.MX8ULP HiFi clock gates, plus shared regmap/lock infrastructure for related reset and mux child devices.
- Important symbols: `clk_imx8ulp_sim_lpav_data`, `clk_imx8ulp_sim_lpav_gate`, `gates[]`, custom regmap lock callbacks, and `devm_auxiliary_device_create(..., "reset", ...)`.
- Dependencies: `imx8ulp-clock.h`, auxiliary bus, regmap, gate registration by parent-data, DT population for child devices.
- Integration role: registers three gate clocks (`hifi_core`, `hifi_pbclk`, `hifi_plat`), exports them as a onecell provider, creates a reset auxiliary device, then populates child mux/reset devices.
- Risks/study notes: lock is intentionally shared across direct gate writes and regmap users; only `SYSCTRL0` bit positions are manipulated here, so other SIM functionality lives in children not shown.
