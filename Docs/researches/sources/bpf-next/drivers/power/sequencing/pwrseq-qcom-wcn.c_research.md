# Research: sources/bpf-next/drivers/power/sequencing/pwrseq-qcom-wcn.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/sequencing/pwrseq-qcom-wcn.c`
Purpose: pwrseq provider for Qualcomm WCN/QCA PMU-controlled Bluetooth/WLAN modules.

Important symbols/config: per-family `pwrseq_qcom_wcn_pdata` encodes regulator names, delays, target tables, optional separate `vddio`, and custom match logic. Units model regulator enable, optional `vddio`, reference clock enable, XO clock assertion/deassertion, and BT/WLAN GPIOs; targets expose `"bluetooth"` and `"wlan"`, sometimes sharing the same final unit (`wcn3990`). Matching is based on DT supply properties such as `vddaon-supply`, `vddio-supply`, or `vdd-1.8-xo-supply`.

Dependencies/integration: regulators, GPIOs, optional clocks, OF matching, and the pwrseq core. Probe registers the provider after acquiring all rails and control lines.

Risks/study notes: one deliberate workaround keeps `wlan-enable` as `GPIOD_ASIS` instead of driving it low, because toggling it can drop the PCIe link; that means initial state may depend on firmware/bootloader. The per-chip sequencing tables are dense but the structure is regular: study `pdata`, then unit dependency arrays, then target `post_enable` timing for each hardware family.
