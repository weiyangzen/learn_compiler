# Research: sources/bpf-next/drivers/pinctrl/renesas/Kconfig

Source group: `group-003037-35f758ed7a43`
Grouped report: `Docs/researches/groups/group-003037-35f758ed7a43_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/Kconfig`
- Purpose: Kconfig menu for all Renesas pinctrl drivers, covering legacy SH/R-Mobile/R-Car PFC drivers and newer RZ-family pinctrl/GPIO drivers.
- Important symbols: umbrella `PINCTRL_RENESAS`; layering helpers `PINCTRL_SH_PFC`, `PINCTRL_SH_PFC_GPIO`, `PINCTRL_SH_FUNC_GPIO`; many SoC options (`PINCTRL_PFC_*`, `PINCTRL_RZA1`, `PINCTRL_RZG2L`, `PINCTRL_RZT2H`, `PINCTRL_RZV2M`, etc.).
- Dependencies/configuration: `PINCTRL_RENESAS` defaults on for `ARCH_RENESAS || SUPERH` and auto-selects SoC drivers from architecture symbols. Newer drivers usually depend on `OF` and generic pinctrl helpers; `PINCTRL_RZT2H` additionally depends on `64BIT`.
- Integration role: build-time switchboard. It controls which SoC description files and common backends are compiled, and encodes which drivers are core pinctrl-only versus pinctrl+GPIO.
- Risks: config-to-object mapping is not always 1:1; several SoC configs reuse another SoC’s implementation file, so Kconfig additions must stay aligned with `Makefile`, `core.c` OF matches, and the actual shared pinmux data.
- Study notes: `PINCTRL_SH_FUNC_GPIO` explicitly keeps legacy “function GPIO” support alive for old SH platforms, separate from normal GPIO-port handling.
