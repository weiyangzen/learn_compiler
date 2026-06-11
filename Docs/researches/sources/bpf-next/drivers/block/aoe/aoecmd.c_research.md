# Research: sources/bpf-next/drivers/block/aoe/aoecmd.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/block/aoe/aoecmd.c`
Purpose: AoE command engine handling request segmentation, frame allocation, transmission, retransmission, target congestion control, response dispatch, and async completion threads.

Important symbols/configuration: module params `aoe_deadsecs`, `aoe_maxout`; frame/tag helpers (`newtag`, `newframe`, `fhash`, `resend`); ATA request builders (`ata_rw_frameinit`, `aoecmd_ata_rw`, `aoecmd_ata_id`); config packet generation/response handling; retransmit timer `rexmit_timer`; completion threading (`ktio`, `ktcomplete`, `aoe_ktstart/stop`); exported work entry `aoecmd_work`.

Dependencies/integration: tightly coupled to `aoeblk` request queues/mempool, `aoedev` lifecycle, `aoenet_xmit` transport, and Linux kthreads/workqueues/timers/skbuff APIs.

Risks: this is the concurrency hotspot: shared lists, per-device lock, per-CPU completion queues, refcounting via `aoedev_put`, and deferred retransmit queues must stay consistent; target “taint” and congestion heuristics are heuristic, not protocol-guaranteed; packet cloning/allocation failures can stall throughput.

Study notes: tags encode jiffies in low 16 bits for timeout accounting; the driver multiplexes I/O over multiple targets/interfaces and dynamically avoids bad paths via `taint` and `ifrotate`.
