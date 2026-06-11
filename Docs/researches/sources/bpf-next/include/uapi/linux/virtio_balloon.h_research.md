# Research: sources/bpf-next/include/uapi/linux/virtio_balloon.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_balloon.h`
- Purpose: virtio balloon device feature/config/statistics ABI for guest memory inflation/deflation and reporting.
- Important symbols: feature bits `VIRTIO_BALLOON_F_*`, PFN granularity `VIRTIO_BALLOON_PFN_SHIFT`, config struct `virtio_balloon_config`, stat tags `VIRTIO_BALLOON_S_*`, and packed stat element `virtio_balloon_stat`.
- Dependencies/integration: depends on standard virtio headers and `linux/types.h`; used by guest drivers and hypervisors for config-space exchange plus virtqueue payloads.
- Risks/study notes: the comment explicitly calls out `virtio_balloon_stat` as packed for legacy ABI reasons and warns it is suboptimal; union field naming preserves backwards compatibility, so code should treat `free_page_hint_cmd_id`/`free_page_report_cmd_id` as the same slot.
