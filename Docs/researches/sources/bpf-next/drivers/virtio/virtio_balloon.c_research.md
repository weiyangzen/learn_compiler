# Research: sources/bpf-next/drivers/virtio/virtio_balloon.c

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virtio/virtio_balloon.c`
- Purpose: virtio balloon driver implementing inflate/deflate, stats reporting, free-page hinting, page reporting, OOM deflation, migration support, and PM integration.
- Important symbols: `struct virtio_balloon`, work items `update_balloon_stats_work`, `update_balloon_size_work`, `report_free_page_work`; queue helpers `tell_host`, `fill_balloon`, `leak_balloon`; feature-dependent paths around `VIRTIO_BALLOON_F_STATS_VQ`, `FREE_PAGE_HINT`, `REPORTING`, `DEFLATE_ON_OOM`, `PAGE_POISON`.
- Dependencies: virtio core/queues/config, generic balloon framework, shrinker API, page reporting, OOM notifier, PM wakeup APIs, and optional migration support.
- Integration role: turns hypervisor balloon targets and ancillary virtio-balloon features into Linux MM interactions; config-changed callbacks schedule freezable work rather than doing balloon changes inline.
- Risks: many behaviors are feature-conditional and stateful, so teardown ordering matters; `tell_host()` waits synchronously for host ack, which can stall work paths; free-page hinting/reporting has several queue-size and config-id assumptions; memory accounting is in balloon-page units, not native pages.
- Study notes: legacy balloon config is explicitly little-endian; balloon size adjustments are incremental and requeue until target is reached; wakeup-source handling is manual because transport and driver wakeup sources cannot be nested directly.
