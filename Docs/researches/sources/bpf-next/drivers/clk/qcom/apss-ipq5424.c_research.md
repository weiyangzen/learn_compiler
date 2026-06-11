# Research: sources/bpf-next/drivers/clk/qcom/apss-ipq5424.c

Source group: `group-001118-e450781be68e`
Grouped report: `Docs/researches/groups/group-001118-e450781be68e_research.md`

## `sources/bpf-next/drivers/clk/qcom/apss-ipq5424.c`
Purpose: APSS/L3 clock controller for IPQ5424, modeling CPU and L3 PLLs, their RCG sources, branch clocks, and an interconnect clock link.

Important symbols/configuration:
- Two alpha PLLs:
  - `ipq5424_apss_pll` at `0x0`
  - `ipq5424_l3_pll` at `0x10000`
- Two RCGs with frequency tables:
  - `apss_silver_clk_src`: 816 MHz, 1.416 GHz, 1.8 GHz
  - `l3_clk_src`: 816 MHz, 984 MHz, 1.272 GHz
- Critical branches:
  - `apss_silver_core_clk`
  - `l3_core_clk`
  Both are `CLK_IS_CRITICAL | CLK_SET_RATE_PARENT`.
- `qcom_cc_desc` also carries interconnect metadata:
  - `icc_hws` mapping `{ MASTER_CPU, SLAVE_L3, L3_CORE_CLK }`
  - `sync_state = icc_sync_state`

Dependencies/integration:
- Uses the common Qualcomm clock-controller framework (`qcom_cc_probe()`), alpha PLL support, RCG/branch helpers, and interconnect bindings.
- Exposes named clock IDs from `dt-bindings/clock/qcom,apss-ipq.h`.
- `driver_data` enumerates alpha PLLs for common framework setup.

Risks:
- Arrays and identifiers use the typo `ipa5424_*` in several names (`ipa5424_apss_plls`, `ipa5424_apss_driver_data`); harmless if consistent, but error-prone.
- Frequency tables contain only PLL-parented entries; no explicit lower-speed safe entries are modeled in the table itself.
- Critical CPU/L3 clocks mean registration/order failures are high impact.

Study notes:
- This file is one of the few in the set that explicitly ties clock registration to interconnect topology.
- Parent indices use DT parent slots (`DT_XO`, `DT_CLK_REF`) instead of fixed `fw_name` strings, making the provider wiring more positional.
