# Research: sources/bpf-next/include/linux/clk/analogbits-wrpll-cln28hpc.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/clk/analogbits-wrpll-cln28hpc.h`
- Purpose: configuration interface for the Analog Bits WRPLL CLN28HPC PLL algorithm.
- Important symbols/configuration: `DIVQ_VALUES` sizes the cached output-rate sweep; `struct wrpll_cfg` stores divider fields (`divr`, `divf`, `divq`), mode flags, loop-filter `range`, cached rates, and search-state helpers (`max_r`, `init_r`); flag masks distinguish bypass, reset, and internal/external feedback.
- Dependencies: only depends on `<linux/types.h>`, so the PLL math/configuration logic is intentionally isolated from CCF types.
- Integration role: likely used by a provider driver that computes register programming for a target PLL rate, then writes hardware-specific registers using the filled `wrpll_cfg`.
- Risks: comments note external feedback is not yet supported; field semantics are hardware-facing rather than human-facing (`divr/divf` are actual divisors minus one, `divq` is logarithmic), so off-by-one errors are an obvious hazard.
- Study notes: the header is algorithm-focused, not a full driver API. `wrpll_configure_for_rate()` computes a config; `wrpll_calc_output_rate()` and `wrpll_calc_max_lock_us()` are readback/timeout helpers.
