# Research: sources/bpf-next/include/linux/writeback.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/writeback.h`
Core writeback interface for filesystems, MM dirty throttling, and cgroup writeback. Important definitions are `enum writeback_sync_modes`, `struct writeback_control`, `struct wb_domain`, `struct dirty_throttle_control`, helpers like `wbc_to_write_flags()` / `wbc_to_tag()`, and the large set of inode/sb/writepages/dirty-throttling APIs. Dependencies span workqueues, FS, block layer, folios, backing-devs, flex proportions, and optional cgroup writeback; study risks are high because behavior changes materially with `CONFIG_CGROUP_WRITEBACK`, and several fields in `writeback_control` and `wb_domain` encode throttling policy rather than mere state.
