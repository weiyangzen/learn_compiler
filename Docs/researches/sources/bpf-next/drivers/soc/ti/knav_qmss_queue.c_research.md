# Research: sources/bpf-next/drivers/soc/ti/knav_qmss_queue.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/ti/knav_qmss_queue.c`
- Purpose: main Keystone QMSS driver handling DT-driven queue manager setup, descriptor regions, link RAM, queue/pool allocation APIs, PDSP firmware loading, IRQ/notifier plumbing, and debugfs.
- Important symbols: `knav_queue_open()/close()/push()/pop()`, `knav_pool_create()/destroy()`, `knav_queue_init_qmgrs()`, `knav_queue_setup_regions()`, `knav_queue_setup_pdsps()`, `knav_queue_init_queues()`, global `kdev`.
- Dependencies/integration: uses DT subtrees `qmgrs`, `pdsps`, `queue-pools`, `descriptor-regions`; integrates with accumulator ops from `knav_qmss_acc.c`, runtime PM, firmware loading (`ks2_qmss_pdsp_acc48.bin`), and public QMSS APIs.
- Risks: global singleton `kdev` again implies one active device model; queue handle tracking mixes RCU and a global mutex; many allocations/probes are “best effort” and continue past bad child nodes, so partial configurations are expected.
- Study notes: queue ranges abstract different delivery modes: plain GP queues, IRQ-backed QPEND queues, and accumulator-backed queues; descriptor pools are carved from configured descriptor regions and internally backed by ordinary QMSS queues.
