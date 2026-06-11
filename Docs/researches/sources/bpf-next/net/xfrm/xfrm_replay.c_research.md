# Research: sources/bpf-next/net/xfrm/xfrm_replay.c

Source group: `group-004160-bfe880b87d41`
Grouped report: `Docs/researches/groups/group-004160-bfe880b87d41_research.md`

## `sources/bpf-next/net/xfrm/xfrm_replay.c`
- Purpose: implements inbound anti-replay validation and outbound sequence allocation for XFRM states, supporting legacy, bitmap, and ESN replay modes.
- Important symbols: `xfrm_replay_check()`, `xfrm_replay_recheck()`, `xfrm_replay_advance()`, and `xfrm_replay_overflow()` are the main mode-dispatch APIs. `xfrm_replay_seqhi()` computes ESN high bits. `xfrm_init_replay()` validates replay configuration and selects `x->repl_mode`.
- Data structures/configuration: legacy mode uses `x->replay`; BMP/ESN use `x->replay_esn` and bitmap storage sized by `bmp_len`. ESN requires `XFRM_STATE_ESN`; offload builds change overflow accounting under `CONFIG_XFRM_OFFLOAD`.
- Dependencies/integration: uses `struct xfrm_state` replay fields, `XFRM_SKB_CB` sequence metadata, audit helpers (`xfrm_audit_state_replay*`), KM async event notifications (`km_state_notify` via `xfrm_replay_notify*`), timers (`x->rtimer`), and device ESN sync (`xfrm_dev_state_advance_esn`).
- Integration role: this is the sequence-window correctness layer between packet processing and SA state. Input paths call check/recheck/advance; output paths call overflow helpers to allocate per-packet or per-GSO sequence numbers.
- Risks: ESN wrap and bitmap index math are subtle; mistakes would accept replays or drop valid packets. Notify logic assumes the state lock is held. Offload and GSO paths must keep software and hardware-visible sequence state aligned, especially around wrap.
- Study notes: compare the three mode families side by side. The difference between `check` and `recheck` matters mainly for ESN, where cached high-bit interpretation can go stale.
