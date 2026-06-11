# Research: sources/bpf-next/net/ipv4/tcp_cdg.c

Source group: `group-004071-d7276d50b9c9`
Grouped report: `Docs/researches/groups/group-004071-d7276d50b9c9_research.md`

## `sources/bpf-next/net/ipv4/tcp_cdg.c`
- Purpose: CAIA Delay-Gradient congestion control using RTT gradients rather than pure loss, with optional HyStart, shadow window, inefficacy detection, and tolerance heuristics.
- Important symbols/config: module params `window`, `backoff_beta`, `backoff_factor`, `hystart_detect`, `use_ineff`, `use_shadow`, `use_tolerance`; state in `struct cdg` tracks RTT min/max pairs, gradient ring buffer, backoff counters, shadow window, and delayed-ACK filter state.
- Core logic: `tcp_cdg_acked()` collects RTT extrema; `tcp_cdg_grad()` computes current/smoothed delay gradient; `tcp_cdg_backoff()` probabilistically enters CWR using `nexp_u32(grad * backoff_factor)`; `tcp_cdg_ssthresh()` selects backoff/shadow/tolerance reduction policy.
- Dependencies/integration: standard `tcp_congestion_ops` hooks plus CA events (`CA_EVENT_CWND_RESTART`, `CA_EVENT_COMPLETE_CWR`), `tcp_enter_cwr()`, Reno helpers for additive growth and undo, and per-socket private storage.
- Risks: behavior changes materially with sysfs/module parameters; memory allocation failure for `gradients` silently degrades to `window = 1`; probabilistic backoff and tolerance state can be hard to reason about in tests.
- Study notes: distinct from Vegas-style delay controllers because it uses RTT gradients and explicit effectual/ineffectual backoff tracking. `nexp_u32()` is a hand-rolled fixed-point negative exponential approximation worth isolating.
