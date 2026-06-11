# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_coex.c

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_coex.c`
- Purpose: simple WLAN/BT coexistence transmit scheduler and common-packet receive hook for RSI devices.
- Important symbols: `rsi_coex_send_pkt()`, `rsi_coex_recv_pkt()`, `rsi_coex_attach()`, `rsi_coex_detach()`, scheduler thread helpers, and `rsi_map_coex_q()`.
- Implementation details: packets are mapped into coexistence queues; BT queue traffic is deferred to a dedicated thread/event loop, while common/WLAN traffic is either dropped on iface-down or sent immediately to management/data paths.
- Dependencies: RSI thread/event utilities, HAL send functions, management receive handling, and queue definitions from coexistence headers.
- Integration role: optional layer inserted when `CONFIG_RSI_COEX` and a compatible runtime mode are enabled; `rsi_91x_core.c` routes WLAN packets through it when `coex_mode > 1`.
- Risks: `rsi_coex_determine_coex_q()` overwrites the selected queue in fixed order, so WLAN has highest priority and COMMON lowest; `rsi_coex_sched_tx_pkts()` only actively services `RSI_COEX_Q_BT` in the visible code.
- Study notes: this is a narrow coexistence shim, not a full cross-technology arbiter; the thread exists mainly to serialize deferred BT sends.
