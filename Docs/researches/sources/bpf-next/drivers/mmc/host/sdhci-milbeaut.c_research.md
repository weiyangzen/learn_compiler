# Research: sources/bpf-next/drivers/mmc/host/sdhci-milbeaut.c

Source group: `group-002322-4b4f9dd39aef`
Grouped report: `Docs/researches/groups/group-002322-4b4f9dd39aef_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-milbeaut.c`
- Purpose: Socionext/Fujitsu MILBEAUT SDHCI platform driver layered on generic `sdhci` with vendor bridge/controller init, voltage switching, and reset sequencing.
- Important symbols/configuration: `struct f_sdhost_priv` stores `iface`/`core` clocks and `fujitsu,cmd-dat-delay-select`; `sdhci_milbeaut_ops` overrides `.voltage_switch`, `.get_min_clock`, `.reset`, `.set_power`; bridge registers `MLB_SOFT_RESET`, `MLB_CR_SET`, `MLB_CDR_SET`, `MLB_WP_CD_LED_SET` program timeout/base clock parameters derived from `clk_get_rate(priv->clk)`.
- Dependencies: generic SDHCI core (`sdhci_alloc_host`, `sdhci_add_host`, `sdhci_reset`), Fujitsu vendor register definitions from `sdhci_f_sdh30.h`, DT parsing (`mmc_of_parse`, `sdhci_get_of_property`), clock framework.
- Integration role: probe allocates host, sets SDHCI quirks, maps I/O, enables `iface` and `core` clocks, runs `sdhci_milbeaut_init()`, then registers the host; remove disables host and clocks.
- Risks: `mmc_of_parse()` failure leaks the allocated host because probe returns directly after `sdhci_alloc_host()`; if `dev_of_node(dev)` is false, clocks are never obtained but `sdhci_milbeaut_init()` still calls `clk_get_rate(priv->clk)`; error unwind does not call `sdhci_free_host()`. Reset logic depends on 10 ms clock stability polling and hard-coded vendor timing writes.
- Study notes: initialization order matters: assert/deassert bridge reset, stop SD clock, program bridge timing registers, then vendor I/O/AHB settings. `enable_cmd_dat_delay` is applied both during reset and vendor init.
