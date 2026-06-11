# Research: sources/bpf-next/include/linux/ceph/cls_lock_client.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/ceph/cls_lock_client.h`
Purpose: client-side interface for Ceph OSD class lock operations (`lock`, `unlock`, `break_lock`, `set_cookie`, `lock_info`, `assert_locked`). It depends on `osd_client.h` types like `ceph_osd_client`, `ceph_object_id`, `ceph_object_locator`, and `ceph_osd_request`; integration is via class-method OSD requests, and study should focus on locker identity structs (`ceph_locker*`) plus ownership/lifetime of returned strings and locker arrays.
