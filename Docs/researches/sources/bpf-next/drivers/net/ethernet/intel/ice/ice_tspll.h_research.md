# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_tspll.h

Source group: `group-002507-0be07b34f43f`
Grouped report: `Docs/researches/groups/group-002507-0be07b34f43f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_tspll.h`
- Purpose: public TSPLL declarations and shared CGU constants.
- Important symbols/configuration: `struct ice_tspll_params_e82x` describes the per-frequency PLL divisors used in `ice_tspll.c`; constants like `ICE_CGU_REF_CLK_BYP0_DIV`, `ICE_TSPLL_CK_REFCLKFREQ_E825`, and `ICE_TSPLL_FBDIV_INTGR_E825` encode hardware programming values; prototypes export init, PPS output, bypass mux, and SyncE divider functions.
- Dependencies: ICE core types such as `struct ice_hw` and `enum ice_synce_clk`.
- Integration role: thin interface layer between TSPLL implementation and the rest of the driver.
- Risks: values are hardware-specific magic numbers; misuse outside the supported MAC families would fail at runtime rather than via type checking.
- Study notes: read alongside `ice_tspll.c`; this header is mostly the constant catalog for that implementation.
