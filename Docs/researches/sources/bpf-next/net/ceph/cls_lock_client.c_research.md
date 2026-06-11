# Research: sources/bpf-next/net/ceph/cls_lock_client.c

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/cls_lock_client.c`
- Purpose: implements client-side encoding/decoding for Ceph OSD class `lock` operations such as lock, unlock, break-lock, set-cookie, assert-locked, and get-info.
- Important symbols and deps: request builders `ceph_cls_lock()`, `ceph_cls_unlock()`, `ceph_cls_break_lock()`, `ceph_cls_set_cookie()`, `ceph_cls_assert_locked()`, plus decode helpers `decode_locker()` and `decode_lockers()`. Depends on `ceph_osdc_call()`, OSD request helpers, Ceph encoding macros, and page-backed request buffers.
- Integration, risks, study notes: every operation manually computes encoded buffer size and rejects over-`PAGE_SIZE` requests; returned locker/tag memory ownership is explicit and easy to leak. Good study path: compare buffer-size math with the exact encode sequence for each operation.
