# Research: sources/bpf-next/net/ipv4/tcp_plb.c

Source group: `group-004074-734e1f64df85`
Grouped report: `Docs/researches/groups/group-004074-734e1f64df85_research.md`

## `sources/bpf-next/net/ipv4/tcp_plb.c`
Purpose: Protective Load Balancing state machine for TCP, using sustained congestion as a trigger to rehash the flow onto another path.

Important symbols/configuration:
- `tcp_plb_update_state()` increments or clears `plb->consec_cong_rounds` based on `cong_ratio`.
- `tcp_plb_check_rehash()` decides whether to call `sk_rethink_txhash()` on forced or idle-triggered rehash.
- `tcp_plb_update_state_upon_rto()` pauses PLB after RTO and resets congestion-round state.
- Controlled by per-net sysctls: `sysctl_tcp_plb_enabled`, `_cong_thresh`, `_rehash_rounds`, `_idle_rehash_rounds`, `_suspend_rto_sec`.

Dependencies and integration role:
- Depends on `tcp_plb_state` embedded in TCP state and on generic socket txhash re-selection.
- Updates TCP stats via `LINUX_MIB_TCPPLBREHASH`.
- Meant to be called once per RTT and on RTO from the broader TCP congestion/recovery flow.

Risks:
- Behavior is highly policy-driven by sysctls; bad thresholds could cause excess rehash churn or inert behavior.
- Wrap handling for `pause_until` is explicit but delicate.
- Only rehashes the socket hash; correctness depends on downstream ECMP/WCMP using that entropy.

Study notes:
- Track callers of these helpers to see which congestion signal feeds `cong_ratio`.
- Compare PLB pause logic with timeout-triggered `sk_rethink_txhash()` in `tcp_timer.c`.
