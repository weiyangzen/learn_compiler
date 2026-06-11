# Research: sources/bpf-next/drivers/infiniband/core/agent.h

Source group: `group-001964-de7cd614207c`
Grouped report: `Docs/researches/groups/group-001964-de7cd614207c_research.md`

## `sources/bpf-next/drivers/infiniband/core/agent.h`
- `Purpose:` Small internal header exposing the agent port lifecycle and response-send API.
- `Important symbols/configuration:` Declares `ib_agent_port_open()`, `ib_agent_port_close()`, and `agent_send_response(...)` with the full MAD/GRH/WC/device context needed to form a reply.
- `Dependencies:` Includes `<rdma/ib_mad.h>` and `<linux/err.h>` for RDMA MAD types and error-pointer conventions.
- `Integration role:` Used by other core InfiniBand code that needs to provision per-port MAD response agents or emit replies without depending on `agent.c` internals.
- `Risks and study notes:` No validation contract is documented here; semantics such as `qpn` indexing and OPA length adjustment are only apparent from `agent.c`.
