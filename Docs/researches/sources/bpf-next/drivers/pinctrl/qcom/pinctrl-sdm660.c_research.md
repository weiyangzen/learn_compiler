# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm660.c

Source group: `group-003031-9eb9f9282a4f`
Grouped report: `Docs/researches/groups/group-003031-9eb9f9282a4f_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm660.c`
- Purpose: main TLMM pinctrl driver for SDM660/SDM630.
- Important symbols/config:
  - Three tiles are modeled explicitly via `sdm660_tiles[]` and per-group `.tile` assignments (`NORTH`, `CENTER`, `SOUTH`).
  - `sdm660_pins[]` exposes GPIOs `0-113` plus SDC1/SDC2/SDC1_RCLK pins `114-120`.
  - The mux namespace is broad: BLSP SPI/I2C/UART/UIM, camera, QDSS, QSPI, MI2S, UIM, GPS/nav, vsense, SSC, power/debug, etc.
  - `sdm660_groups[]` maps each pin to up to 10 mux options; `sdm660_mpm_map[]` provides wakeup routing.
- Dependencies: `pinctrl-msm.h`, generic platform/of driver flow, `msm_pinctrl_probe()`.
- Integration role:
  - Matches both `"qcom,sdm660-pinctrl"` and `"qcom,sdm630-pinctrl"`.
  - Uses the generic MSM core plus SoC tables to expose TLMM pinctrl/gpio behavior.
  - SD card pins are represented as separate fixed-function groups via `SDC_QDSD_PINGROUP`.
- Risks:
  - Large function surface with many similarly named variants (`phase_flag0..31`, `qdss_gpio0..15`, multiple BLSP routing options) is error-prone.
  - Some group definitions are effectively placeholders with all `_` functions, so consumers must not assume every pin has meaningful muxing.
  - Tile assignment is part of correctness here; a bad `.tile` can break register addressing even if pin numbers are right.
- Study notes: track how numbered QDSS/phase-flag functions differ from aggregate `qdss_gpio`/`gpio`; also note that `ngpios = 114` excludes the SDC-only pins.
