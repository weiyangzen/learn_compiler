# Research: sources/bpf-next/drivers/hte/hte-tegra194-test.c

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hte/hte-tegra194-test.c`
- Purpose: sample HTE consumer driver showing how to request timestamps for a GPIO line and a LIC IRQ line, then log callback results.
- Important symbols: singleton `hte` struct stores GPIOs, IRQ, descriptor array, and timer; `process_hw_ts()` prints timestamp events; `tegra_hte_test_probe()` sets up GPIOs, requests a rising-edge IRQ on the input, counts DT timestamp entries with `of_hte_req_count()`, initializes descriptors via `hte_init_line_attr()`, binds them with `hte_ts_get()`, and requests timestamps with `devm_hte_request_ts_ns()`.
- Dependencies/integration: uses generic HTE consumer APIs plus GPIO descriptor/IRQ APIs. DT drives line selection through `timestamps` and `timestamp-names`.
- Risks: global singleton means only one instance is really supported; cleanup only frees GPIO IRQ/GPIOs/timer and relies on devm for HTE requests; first descriptor relies on IRQ request side effects to define edge flags rather than setting them explicitly here.
- Study notes: this file is the clearest consumer-side example for the HTE API flow: `hte_init_line_attr()` -> `hte_ts_get()` -> `devm_hte_request_ts_ns()`.
