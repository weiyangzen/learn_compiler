# Research: sources/bpf-next/drivers/regulator/pcap-regulator.c

Source group: `group-003128-f697b3977e99`
Grouped report: `Docs/researches/groups/group-003128-f697b3977e99_research.md`

## `sources/bpf-next/drivers/regulator/pcap-regulator.c`
- Purpose: regulator driver for Motorola PCAP2, exposing table-based voltage rails and switchers through parent `ezx_pcap` register helpers.
- Important symbols: voltage tables `V1_table` through `SW2_table`; `struct pcap_regulator` encodes per-rail register/bit positions for enable, selector, standby, and low-power fields; `vreg_table[]` is the hardware map; `pcap_regulators[]` is the exported descriptor array.
- Control model: selectors are encoded directly into register bitfields via `pcap_regulator_{set,get}_voltage_sel()`; enable/disable/is_enabled operate on single bits with `ezx_pcap_set_bits()` and `ezx_pcap_read()`. Some rails have `NA` markers where certain controls are unsupported.
- Dependencies/integration: child platform devices are expected to be instantiated one regulator at a time, with `pdev->id` indexing `pcap_regulators[]`; the parent provides the `ezx_pcap_*` accessors and optional platform init data.
- Risks: no OF integration is visible here; unsupported controls return `-EINVAL` at runtime rather than being hidden from the ops table; some standby/low-power metadata exists in `vreg_table[]` but is not used by the regulator ops exported in this file.
- Study notes: this is a compact legacy-style driver. The design is almost entirely “descriptor + bit-position table,” with no notifier, IRQ, or DT parsing logic.
