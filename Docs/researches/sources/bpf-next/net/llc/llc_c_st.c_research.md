# Research: sources/bpf-next/net/llc/llc_c_st.c

Source group: `group-004087-125fde6276e0`
Grouped report: `Docs/researches/groups/group-004087-125fde6276e0_research.md`

## `sources/bpf-next/net/llc/llc_c_st.c`
- Purpose: declarative LLC2 connection-state machine table. It encodes per-state transitions as `{ event matcher, next_state, qualifier list, action list }` for ADM, SETUP, NORMAL, BUSY, REJ, AWAIT, AWAIT_BUSY, AWAIT_REJ, D_CONN, RESET, ERROR, and TEMP.
- Important symbols: `llc_common_state_trans_*` capture transitions reused across multiple states; per-state arrays like `llc_normal_state_transitions[]` are ordered buckets consumed by `llc_build_offset_table()`/`llc_find_offset()` in `llc_conn.c`; `llc_conn_state_table[]` is the exported state index.
- Dependencies: hard-coupled to `llc_c_ev.h` event predicates, `llc_c_ac.h` action helpers, and `llc_c_st.h` state/transition structs and enum values. The transition arrays rely on zeroed sentinel `llc_common_state_trans_end`.
- Integration role: this file is data for the executor in `llc_conn.c`; no control flow here directly mutates sockets, timers, or PDUs except through action callbacks.
- Risks/study notes: ordering is ABI-like internal contract. If a transition is inserted in the wrong bucket, `llc_find_offset()` will search the wrong slice and silently mis-handle events. Many transitions differ only by qualifiers such as `p_flag`, `retry_cnt`, or `cause_flag`, so understanding protocol behavior requires reading the action helpers. Naming around `llc_await_rejct_*` is typo-prone but internally consistent.
