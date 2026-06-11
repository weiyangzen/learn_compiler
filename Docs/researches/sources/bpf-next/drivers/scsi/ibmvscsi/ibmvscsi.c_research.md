# Research: sources/bpf-next/drivers/scsi/ibmvscsi/ibmvscsi.c

Source group: `group-003209-7c58dc056023`
Grouped report: `Docs/researches/groups/group-003209-7c58dc056023_research.md`

## `sources/bpf-next/drivers/scsi/ibmvscsi/ibmvscsi.c`
- Purpose: IBM POWER virtual SCSI initiator/client driver. It exposes a `scsi_host_template`, exchanges 16-byte CRQ entries with the hypervisor, and sends SRP IUs via DMA to a hosting partition.
- Important symbols/config: module params `max_id`, `max_channel`, `init_timeout`, `max_requests`, `fast_fail`, `client_reserve`; core paths are `ibmvscsi_init_crq_queue()`, `initialize_event_pool()`, `ibmvscsi_queuecommand_lck()`, `ibmvscsi_send_srp_event()`, `ibmvscsi_handle_crq()`, and the login/MAD chain `send_mad_adapter_info()` -> `enable_fast_fail()`/`send_mad_capabilities()` -> `send_srp_login()`.
- Dependencies: Power hypervisor/VIO (`plpar_hcall_norets`, `vio_*`, `asm/vio.h`), Open Firmware properties, SCSI midlayer, SRP transport, and layout/types from `ibmvscsi.h` plus `scsi/viosrp.h`.
- Integration role: probe allocates a `Scsi_Host`, persistent DMA buffers, CRQ page, and event pool; then it registers an SRP rport, negotiates adapter info/capabilities/login, and finally scans the host once `request_limit` becomes valid. Runtime I/O maps SG lists into SRP direct/indirect descriptors and uses CRQ tags as completion correlation.
- Risks: concurrency is intricate across `host_lock`, tasklet context, timers, kthread recovery, and `request_limit` accounting; error paths frequently collapse to `-1`/`DID_ERROR`; large-transfer handling depends on indirect descriptor limits and AIX version quirks; correctness relies on explicit memory barriers (`mb/rmb/wmb`) around CRQ and DMA visibility.
- Study notes: follow the state flow from `ibmvscsi_probe()` to `ibmvscsi_do_work()` and then response handling in `handle_cmd_rsp()`; the driver reserves the last request slots for abort/reset semantics, which explains several “host busy” returns that are not simple queue exhaustion.
