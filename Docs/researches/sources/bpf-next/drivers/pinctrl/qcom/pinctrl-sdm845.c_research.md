# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm845.c

Source group: `group-003031-9eb9f9282a4f`
Grouped report: `Docs/researches/groups/group-003031-9eb9f9282a4f_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sdm845.c`
- Purpose: main TLMM pinctrl driver for SDM845, supporting both DT and ACPI.
- Important symbols/config:
  - `PINGROUP` allows 11 mux entries per pin, reflecting the larger mux space on this SoC.
  - Bases `NORTH`, `SOUTH`, and `EAST` are added directly into register addresses.
  - `sdm845_pinctrl` is the DT path with functions/wakeirq map/dual-edge errata; `sdm845_acpi_pinctrl` is a reduced ACPI path with reserved GPIOs and no function table.
  - `sdm845_pinctrl_probe()` explicitly branches between OF and ACPI using `has_acpi_companion()`.
- Dependencies: `pinctrl-msm.h`, Linux ACPI/OF/platform helpers, `msm_pinctrl_dev_pm_ops`, `msm_pinctrl_probe()`.
- Integration role:
  - Matches `"qcom,sdm845-pinctrl"` in DT and `"QCOM0217"` via ACPI.
  - Supplies muxing for QUP, QDSS, PCIe, storage, audio, UIM, qlink, debug, and display-related signals.
  - Wakeup behavior is driven by `sdm845_pdc_map[]`; power management hooks are attached in the platform driver.
- Risks:
  - DT and ACPI expose different capability sets; ACPI omits functions and wakeirq data, so feature behavior may diverge by firmware path.
  - Large manually curated tables remain the primary maintenance hazard; repeated group entries (`nav_pps`, `qdss_cti`, etc.) deserve extra scrutiny.
  - `ngpios` differs between DT (`151`) and ACPI (`150`), which matters for consumers assuming identical GPIO space.
- Study notes: compare with SDM670 closely; the structure is similar, but SDM845 adds ACPI support, `btfm_slimbus`, `audio_ref`, `spkr_i2s`, and slightly different phase/QSPI wiring.
