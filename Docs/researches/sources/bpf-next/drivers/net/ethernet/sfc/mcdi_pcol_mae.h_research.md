# Research: sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol_mae.h

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol_mae.h`
- Purpose: tiny extension header for MCDI Match-Action Engine definitions not present in the main `mcdi_pcol.h`; it currently exposes only `MC_CMD_MAE_COUNTER_LIST_ALLOC_OUT_COUNTER_LIST_ID_NULL`.
- Important detail: the constant is a sentinel `0xffffffff` meaning “never a real counter”, used as an argument to `MC_CMD_MAE_ACTION_SET_ALLOC` even though the corresponding list-allocation API is noted as unreleased.
- Integration/risk/study: dependency surface is only the broader MCDI protocol headers; risk is semantic drift if firmware later changes the unreleased API contract. Study this as a protocol compatibility shim, not as logic-bearing code.
