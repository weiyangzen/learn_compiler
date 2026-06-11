# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_ps.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_ps.h`
- Purpose: RSI power-save state/model header. It declares PS state enums, firmware sleep parameter structs, host-side PS configuration storage, and entry points for enable/disable/confirm flows.
- Important symbols: `enum ps_state`, `struct ps_sleep_params`, `struct rsi_ps_info`, and functions like `rsi_enable_ps()`, `rsi_disable_ps()`, `rsi_handle_ps_confirm()`, `rsi_conf_uapsd()`. It depends on `rsi_main.h` types indirectly via prototypes.
- Integration/risk/study notes: `struct ps_sleep_params` is embedded in management frames from `rsi_mgmt.h`, so its packed layout is firmware-facing. Risks are state-machine desync (`PS_ENABLE_REQ_SENT`/`PS_ENABLED`) and mismatched default timing constants. Read together with management request assembly and PS confirm handling.
