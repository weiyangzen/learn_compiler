# Research: sources/bpf-next/drivers/clk/spacemit/ccu-k3.c

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spacemit/ccu-k3.c`
Purpose: K3 counterpart to `ccu-k1.c`, defining a much larger SpacemiT K3 clock tree across `APBS`, `MPMU`, `APBC`, `APMU`, and `DCIU`.

Important symbols/configuration: `pll1`..`pll8` use PLLA-style tables via `CCU_PLLA_DEFINE`; additional derived clocks such as `pll1_dx`, `pll2_{66,33,50,25,20}`, `pll6_{80,40,20}` feed peripheral domains; `k3_ccu_*_hws` arrays map dt-binding indices to `clk_hw`; `of_k3_ccu_match` selects per-region data, including a DCIU block absent on K1.

Dependencies: uses the same generic Spacemit CCU layers as K1 plus K3 register/clock-ID headers (`k3-syscon.h`, `spacemit,k3-clocks.h`).

Integration role: SoC description layer for K3, supplying the generic CCU code with hardware topology, register addresses, reset-controller auxiliary-device names, and DT matching.

Risks/study notes: this file has many parent arrays where index order is ABI-like because mux values are raw hardware encodings; several entries deliberately reference `reserved_clk`/`external_clk`, so DT/firmware naming matters; multiple CPU clusters each have independent high-speed PLL sources, making parent ordering especially sensitive.
