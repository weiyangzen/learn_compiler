# Research: sources/bpf-next/drivers/watchdog/imx7ulp_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/imx7ulp_wdt.c`
- Purpose/integration: Watchdog driver for i.MX7ULP/i.MX8ULP/i.MX93 variants, using DT-provided per-SoC timing features and full start/stop/restart/suspend-noirq handling.
- Key symbols/dependencies: Unlock/refresh are hardware-sequenced through `UNLOCK` and `REFRESH` writes to `WDOG_CNT`; `WDOG_CS_ULK` and `WDOG_CS_RCS` polls gate reconfiguration; per-SoC behavior is carried in `struct imx_wdt_hw_feature`.
- Risks/study notes: Register updates disable local IRQs around unlock windows and then poll for state convergence with bounded retries; effective timeout units vary by SoC clock rate/prescaler; restart intentionally spins forever after programming a 1-second timeout, assuming hardware reset will arrive.
