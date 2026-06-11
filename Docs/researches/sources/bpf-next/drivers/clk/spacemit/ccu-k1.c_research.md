# Research: sources/bpf-next/drivers/clk/spacemit/ccu-k1.c

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spacemit/ccu-k1.c`
Purpose: SoC-specific clock tree description for SpacemiT K1. It instantiates PLLs, derived fixed factors, mux/div/gate clocks, groups them by hardware block (`APBS`, `MPMU`, `APBC`, `APMU`), and exposes them through `spacemit_ccu_probe()`.

Important symbols/configuration: `pll{1,2,3}_rate_tbl` hard-code legal PLL register/rate mappings; `CCU_PLL_DEFINE` and `CCU_*_DEFINE` macros materialize hundreds of `struct clk_hw` objects; `k1_ccu_{pll,mpmu,apbc,apmu}_hws` map dt-binding clock IDs to concrete clock instances; `of_k1_ccu_match` binds compatible strings to `spacemit_ccu_data`.

Dependencies: relies on `ccu_common.h`, `ccu_pll.h`, `ccu_mix.h`, `ccu_ddn.h`, Linux CCF APIs, K1 syscon register definitions from `<soc/spacemit/k1-syscon.h>`, and clock IDs from `<dt-bindings/clock/spacemit,k1-syscon.h>`.

Integration role: this file is the K1 registration table for the reusable CCU core. It does not implement clock algorithms itself; it wires register offsets, parent topology, reset-controller names, and DT compatibility to the generic CCU helpers.

Risks/study notes: correctness depends almost entirely on register bit positions and parent ordering in the large macro inventory; there are hardware quirks called out explicitly (`TWSI8` read-always-zero register, `SSPA` needing bit3 when using `i2s_bclk`); some clocks are marked critical or fixed-rate-gated, so misconfiguration can break boot, CPU, bus, or audio timing.
