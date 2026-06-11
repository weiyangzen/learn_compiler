# Research: sources/bpf-next/drivers/scsi/storvsc_drv.c

Source group: `group-003281-94c49fdd3b8f`
Grouped report: `Docs/researches/groups/group-003281-94c49fdd3b8f_research.md`

## `sources/bpf-next/drivers/scsi/storvsc_drv.c`
Purpose: Hyper-V synthetic storage miniport that translates Linux SCSI commands into Hyper-V VMBus `vstor_packet` protocol messages for SCSI, IDE, and Fibre Channel virtual devices.

Important symbols/configuration: wire protocol is defined inline by `enum vstor_packet_operation`, `struct vmscsi_request`, and `struct vstor_packet`. Global tunables include `storvsc_ringbuffer_size`, `storvsc_max_hw_queues`, `storvsc_vcpus_per_sub_channel`, `ring_avail_percent_lowater`, and `logging_level`. `vmstor_proto_version` is negotiated at runtime.

Dependencies/integration: depends on Hyper-V core/VMBus APIs, SCSI midlayer, blk-mq tags, FC transport when enabled, and workqueues for scan/remove handling. `storvsc_probe()` allocates a SCSI host plus `struct storvsc_device`, opens the VMBus channel, negotiates protocol/properties, optionally creates subchannels, then registers/scans the SCSI host.

Data-path notes: `storvsc_queuecommand()` builds a `struct storvsc_cmd_request`, maps scatter-gather into Hyper-V PFN arrays, and sends via `storvsc_do_io()`. Request IDs are derived from blk-mq tags with `storvsc_next_request_id()`. Completion is driven from `storvsc_on_channel_callback()`, which validates packet size/ID, locates the original command by tag, unmaps DMA, and routes to `storvsc_on_receive()` / `storvsc_command_completion()`.

Concurrency/multiqueue: multichannel support is negotiated and implemented via per-CPU/subchannel mapping in `stor_chns[]`, `alloced_cpus`, `get_og_chn()`, and `storvsc_change_target_cpu()`. Queue selection tries current CPU, same NUMA node, then any allocated CPU.

Risks: unsolicited packet handling is subtle; correctness depends on request ID discipline and packet size validation. Suspend/remove require strict draining via `num_outstanding_req` and `destroy` gating. Error handling intentionally rescans/removes LUNs on specific SRB/sense combinations, so upper-layer effects are policy-heavy.

Study notes: read in this order: protocol structs/macros, `storvsc_channel_init()`, `storvsc_queuecommand()`, `storvsc_do_io()`, `storvsc_on_channel_callback()`, then hotplug/error helpers. The code is both transport and policy layer, not just a thin HBA shim.
