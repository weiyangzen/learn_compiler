# Research: sources/bpf-next/drivers/clk/spacemit/ccu_mix.c

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spacemit/ccu_mix.c`
Purpose: generic implementation for SpacemiT “mix” clocks that combine gate, fixed factor, divider, mux, and optional frequency-change trigger behavior.

Important symbols/configuration: `ccu_gate_{enable,disable,is_enabled}` implement normal/inverted gate semantics; `ccu_mix_trigger_fc()` sets `mask_fc` and polls until hardware clears it; `ccu_mix_calc_best_rate()` brute-force searches all parents and divider values; the exported `spacemit_ccu_*_ops` tables cover gate-only, factor-only, mux-only, div-only, and mixed compositions.

Dependencies: Linux CCF plus `ccu_mix.h`/`ccu_common.h`.

Integration role: algorithm engine behind most non-PLL clocks in K1/K3, including muxes, dividers, combined mux-div-gates, and split FC-register variants.

Risks/study notes: `ccu_mix_calc_best_rate()` initializes `best_rate` to 0 and compares with `abs(best_rate - rate)`, which works pragmatically but makes “closest to zero” the implicit first baseline; search is exhaustive but only over integer divisors `1..2^width`; FC polling is only triggered when `reg_fc` is nonzero, so declarations must opt in correctly.
