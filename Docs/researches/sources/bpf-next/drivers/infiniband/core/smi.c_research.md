# Research: sources/bpf-next/drivers/infiniband/core/smi.c

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/smi.c`
Purpose: InfiniBand/OPA directed-route SMP routing logic for send, receive, forwarding, and forwarding-port selection.

- Important symbols: `smi_handle_dr_smp_send()`, `smi_handle_dr_smp_recv()`, `smi_check_forward_dr_smp()`, `smi_get_fwd_port()`, plus OPA counterparts `opa_smi_*`.
- Logic: shared helpers `__smi_handle_dr_smp_send()`, `__smi_handle_dr_smp_recv()`, and `__smi_check_forward_dr_smp()` implement C14 rules from the IB spec using `hop_ptr`, `hop_cnt`, `initial_path`, `return_path`, direction bit, permissive LID handling, and switch/non-switch behavior.
- Dependencies: `rdma/ib_smi.h`, `opa_smi.h`, and caller-provided SMP structs with protocol-specific field layouts.
- Integration role: protocol-state machine used by MAD forwarding/processing paths to decide whether a directed-route SMP is locally handled, forwarded, sent onward, or discarded.
- Risks: correctness is spec-sensitive; off-by-one errors in `hop_ptr` handling would misroute or drop management traffic.
- Study notes: the code is compact but dense; reading it against the cited IB spec clauses is necessary to understand each branch.
