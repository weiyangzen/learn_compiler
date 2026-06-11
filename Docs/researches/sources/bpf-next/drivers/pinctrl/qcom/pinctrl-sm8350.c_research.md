# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8350.c

Source group: `group-003033-0c62206a8e42`
Grouped report: `Docs/researches/groups/group-003033-0c62206a8e42_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8350.c`
- Purpose: SM8350 TLMM driver. It follows the same declarative MSM TLMM pattern but without tile metadata, describing GPIOs, mux functions, special SDC/UFS pins, and wake IRQ wiring.
- Important symbols/config: `PINGROUP`, `SDC_PINGROUP`, `UFS_RESET`, `sm8350_pins[]`, `sm8350_groups[]`, `sm8350_functions[]`, and `sm8350_pdc_map[]`. Function space is broad: QUP/I3C, QSPI, MI2S, UIM, QLINK, GRFC, debug, and display-related signals all coexist in one table.
- Dependencies: common Linux driver headers plus `pinctrl-msm.h`; runtime behavior is still handled by `msm_pinctrl_probe()`.
- Integration role: matches `qcom,sm8350-tlmm` and publishes the SoC description through `sm8350_tlmm` to the generic Qualcomm pinctrl code.
- Risks: `cci_timer` is collapsed into one function family spanning several pins rather than distinct `cci_timer0..4` enums, so readers have to rely on `cci_timer_groups[]` and group positions instead of function-name suffixes. Large contiguous dummy/passthrough areas near the end of `sm8350_groups[]` mean index preservation is critical. Several pins expose overlapping debug/test and production functions, increasing DTS conflict risk.
- Study notes: if comparing with SM8250/SM7150, the structure is simpler because there is no tile field, but the mux namespace is broader and includes modem-oriented GRFC/QLINK routing that is absent in smaller SoCs.
