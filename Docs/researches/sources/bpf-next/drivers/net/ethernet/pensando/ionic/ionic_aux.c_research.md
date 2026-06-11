# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_aux.c

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_aux.c`
Purpose: auxiliary bus registration for exposing RDMA-capable LIFs as auxiliary devices, plus an exported RDMA reset request.

Important symbols/configuration: `aux_ida` allocates unique auxiliary IDs; `ionic_auxbus_register()` only instantiates a `"rdma"` auxiliary device when `IONIC_LIF_CAP_RDMA` is set in `lif.capabilities`; `ionic_request_rdma_reset()` sends `IONIC_CMD_RDMA_RESET_LIF` under `dev_cmd_lock`.

Dependencies: Linux auxiliary bus and IDA APIs, plus `ionic_lif.h`, `ionic_aux.h`, and devcmd helpers.

Integration role: bridges the Ethernet LIF into another driver stack without embedding RDMA logic in the main netdev path. `lif->ionic_adev` becomes the handoff point.

Risks: unregister uses `lif->adev_lock`; registration does not hold that lock while assigning `lif->ionic_adev`, so concurrent teardown expectations depend on unseen callers. Reset request is fire-and-wait but only logs via `pr_warn()` on error, with no propagation to callers.

Study notes: release callback frees both the ID and container allocation, so `auxiliary_device_uninit()` is essential for lifecycle completion.
