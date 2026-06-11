# Research: sources/bcc/src/python/bcc/containers.py

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/src/python/bcc/containers.py`
- Purpose: emits BPF C helper code strings for container-aware filtering by cgroup ID and mount namespace inode.
- Important symbols/configuration: `_cgroup_filter_func_writer`, `_mntns_filter_func_writer`, and `filter_by_containers(args)`; generated code uses pinned maps named `cgroupset` and `mount_ns_set`, with placeholder paths replaced from `args.cgroupmap` and `args.mntnsmap`.
- Dependencies: no direct runtime dependency on `libbcc`; output is C source intended to be concatenated into BPF programs compiled by `BPF`.
- Integration role: helper for tracing tools that want reusable selectors without hardcoding the filter logic in each script.
- Risks: map path values are inserted by raw string replacement, so invalid/unescaped content would directly affect generated C; mount namespace support duplicates a kernel-private `struct mnt_namespace` layout and conditionally carries a removed field for `< 5.11`, so kernel drift is a maintenance point.
- Study notes: the generated `_mntns_filter()` returns `0` on probe-read failures, meaning “do not filter out”; `container_should_be_filtered()` is an OR of both filters, so absence from either selected set causes exclusion.
