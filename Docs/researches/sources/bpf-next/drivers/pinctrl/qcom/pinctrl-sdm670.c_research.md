# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm670.c

Source group: `group-003031-9eb9f9282a4f`
Grouped report: `Docs/researches/groups/group-003031-9eb9f9282a4f_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm670.c`
- Purpose: main TLMM pinctrl driver for SDM670.
- Important symbols/config:
  - Register base is encoded directly in each group via `NORTH`, `SOUTH`, `WEST` constants, rather than via a named tile array.
  - `PINGROUP_DUMMY` is a key design choice: unavailable/unrequestable GPIO numbers still get placeholder group entries so group indexes stay aligned with pin numbers.
  - `sdm670_pins[]` has GPIOs `0-149` plus `ufs_reset` and SDC1/SDC2 pins `150-157`; `ngpios = 151`.
  - `sdm670_reserved_gpios[]` and `sdm670_pdc_map[]` constrain usable GPIOs and wake routing; `wakeirq_dual_edge_errata = true`.
- Dependencies: `pinctrl-msm.h`, common MSM probe path, DT platform driver.
- Integration role:
  - Provides the mux map for QUP, QDSS, TSIF, TGU, PCIe, audio, UIM, GPS/nav, qlink, and storage pins.
  - Dummy groups and reserved GPIOs are part of the public behavior exposed through the shared core.
- Risks:
  - Sparse numbering is intentional; clients must not request dummy groups like `58-64`, `69-74`, or `104`.
  - Several lists intentionally repeat GPIO names (`nav_pps`, `gps_tx`), which can obscure whether duplication is semantic or accidental.
  - Mixed register bases plus dummy slots make off-by-one/indexing mistakes particularly easy during maintenance.
- Study notes: understand why `gpio_groups[]` omits dummy/reserved numbers, and how `PINGROUP_DUMMY` preserves pinctrl-core indexing while denying control over unavailable pins.
