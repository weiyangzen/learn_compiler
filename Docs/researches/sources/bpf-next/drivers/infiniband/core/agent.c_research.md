# Research: sources/bpf-next/drivers/infiniband/core/agent.c

Source group: `group-001964-de7cd614207c`
Grouped report: `Docs/researches/groups/group-001964-de7cd614207c_research.md`

## `sources/bpf-next/drivers/infiniband/core/agent.c`
- `Purpose:` Maintains per-port MAD responder agents for SMI/GSI and sends management responses back to requesters using address handles derived from received work completions.
- `Important symbols/configuration:` `struct ib_agent_port_private` stores up to two agents indexed by QP (`agent[0]` SMI, `agent[1]` GSI). Global registry is `ib_agent_port_list` under `ib_agent_port_list_lock`. `agent_send_response()` builds an AH via `ib_create_ah_from_wc()`, allocates a send MAD with `ib_create_send_mad()`, copies the response payload, and posts it. OPA handling truncates to `IB_MGMT_MAD_SIZE` if base version is not OPA.
- `Dependencies:` RDMA core MAD and AH helpers from `ib_mad`, device capability checks like `rdma_cap_ib_smi/cm/switch`, and internal headers `agent.h`, `smi.h`, `mad_priv.h`.
- `Integration role:` `ib_agent_port_open()`/`ib_agent_port_close()` are device-port lifecycle hooks that register/unregister send-only MAD agents; `agent_send_handler()` is the completion cleanup path for sent responses.
- `Risks and study notes:` `qpn` is used as an array index into `agent[2]`, so correctness depends on callers passing only supported queue numbers. Switches special-case port lookup with port `0` but still stamp outgoing WR `port_num`. Lifetime is list-based and manually synchronized; follow open/close call sites when studying teardown ordering.
