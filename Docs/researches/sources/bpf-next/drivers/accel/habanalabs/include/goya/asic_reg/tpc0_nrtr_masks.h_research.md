# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_nrtr_masks.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_nrtr_masks.h`
Purpose: auto-generated bitfield definitions for `TPC0_NRTR`, labeled `IF_NRTR`, likely a network/router-style fabric interface for TPC0.

Important symbols/configuration: `HBW_MAX_CRED` and `LBW_MAX_CRED` split credits across write/read request/response channels; `DBG_[E/W/N/S/L]_ARB*` expose arbitration choices and maximum credits per direction; `SPLIT_*` fields configure ordering, default mesh, rate limiting, saturation, and timeout behavior; `HBW_RANGE_*` and `LBW_RANGE_*` define address range hit/mask/base filters; `RGLTR_*` and scramble bits enable regulatory/test and address scrambling behavior.

Dependencies/integration role: pairs with the `tpc0_nrtr_regs.h` address map and would be used by low-level fabric tuning or bring-up code for the TPC interconnect path.

Risks: ordering bits (`FORCE_WAK_ORDER`, `FORCE_STRONG_ORDER`) and rate-limit parameters can change correctness/performance tradeoffs; credit and range programming mistakes may starve traffic or route it incorrectly; some naming appears typo-prone (`WPLIT_WR_TST_TOLEN`), so grep-based reuse may miss it.

Study notes: this header is organized around three themes: arbitration/credits, split transaction control, and address-range classification. It looks like policy/control rather than functional compute configuration.
