# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_api.h

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_api.h`
Purpose: exported internal API header for other kernel consumers or sibling modules, especially around auxiliary/RDMA integration.

Important symbols/configuration: `struct ionic_aux_dev`, `struct ionic_admin_ctx`, `struct ionic_intr_info`, and APIs like `ionic_adminq_post_wait()`, `ionic_error_to_errno()`, interrupt reservation, CMB allocation, and `ionic_request_rdma_reset()`.

Dependencies: auxiliary bus, `ionic_if.h`, `ionic_regs.h`, and forward knowledge of `struct ionic_lif`.

Integration role: exposes a narrower, more stable interface than the full private driver headers, including functions exported in `NET_IONIC` namespace from `ionic_aux.c` and `ionic_dev.c`.

Risks: comments promise asynchronous/reset semantics that must stay aligned with implementation elsewhere. Interrupt affinity storage is pointer-based (`cpumask_var_t *affinity_mask`), so lifetime must be managed carefully by unseen code.

Study notes: this header is the best clue that the Ethernet driver is intended to cooperate with an RDMA auxiliary driver via shared LIF resources and CMB/interrupt allocation.
