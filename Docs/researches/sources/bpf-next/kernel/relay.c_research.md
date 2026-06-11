# Research: sources/bpf-next/kernel/relay.c

Source group: `group-003930-241651623231`
Grouped report: `Docs/researches/groups/group-003930-241651623231_research.md`

## `sources/bpf-next/kernel/relay.c`
- Purpose: Implements the kernel-to-userspace relay channel core used by relayfs-style buffered tracing/log transport, including per-CPU/global channel buffers, mmap support, file operations, hotplug handling, and sub-buffer lifecycle management.
- Important symbols/configuration: Global channel registry uses `relay_channels_mutex` and `relay_channels`. Buffer creation/teardown is handled by `relay_alloc_buf()`, `relay_create_buf()`, `relay_destroy_buf()`, `relay_open_buf()`, and `relay_close_buf()`. Data movement centers on `relay_switch_subbuf()`, `relay_subbufs_consumed()`, and file-side readers `relay_file_read_*()`. Userspace exposure is through `relay_file_operations` with `.open`, `.poll`, `.mmap_prepare`, `.read`, `.release`.
- Dependencies: Uses per-CPU storage, vmalloc/vmap, page allocation, irq_work, wait queues, dentries/inodes, file operations, user-copy helpers, CPU hotplug iteration, and client-provided `struct rchan_callbacks` (`create_buf_file`, `remove_buf_file`, optional `subbuf_start`).
- Integration role: Provides a reusable buffered transport primitive for in-kernel producers and userspace consumers. Each channel owns one buffer per CPU unless `is_global` collapses storage, and the callback interface lets a client integrate channel files into its own filesystem layout.
- Risks: Buffer accounting is subtle. Correctness depends on consistent handling of `subbufs_produced`, `subbufs_consumed`, per-subbuffer padding, overwrite/full conditions, and wraparound of read/write positions. `relay_switch_subbuf()` and the read-side helpers are the critical invariants. Hotplug adds another edge: channels are tracked globally so buffers can be created for newly prepared CPUs.
- Study notes: Read the write-side first (`relay_switch_subbuf()` and reset/open helpers), then the read-side (`relay_file_read_avail()`, `relay_file_read_start_pos()`, `relay_file_read_end_pos()`). The mmap path is simple by comparison: pages are allocated individually, `vmap()`ed, and faulted back with `vmalloc_to_page()`.
