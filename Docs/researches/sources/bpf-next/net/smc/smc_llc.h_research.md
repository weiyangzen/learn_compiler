# Research: sources/bpf-next/net/smc/smc_llc.h

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_llc.h`
Purpose: public LLC constants, message-type IDs, helpers, and cross-file function declarations.

Important symbols/config:
- Timers and flags: `SMC_LLC_WAIT_FIRST_TIME`, `SMC_LLC_WAIT_TIME`, `SMC_LLC_TESTLINK_DEFAULT_TIME`, `SMC_LLC_FLAG_RESP`.
- Message types: `SMC_LLC_CONFIRM_LINK` through v2 variants like `SMC_LLC_REQ_ADD_LINK_V2`.
- Reason codes for delete-link requests/responses.
- Helper macros/inlines: `smc_link_downing`, `smc_llc_usable_link`, `smc_llc_set_termination_rsn`.

Dependencies/integration:
- Used widely by core and IB code to trigger or interpret reconfiguration and teardown.

Risks:
- `smc_link_downing` performs state transition via `cmpxchg`; callers rely on this side effect, not just the boolean result.
- Versioned message IDs are transport ABI constants and must stay aligned with RX registration in `smc_llc.c`.

Study notes:
- Treat this as the LLC control-plane ABI summary.
