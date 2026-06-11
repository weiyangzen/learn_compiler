# Research: sources/bpf-next/fs/jffs2/summary.c

Source group: `group-003598-08c7815d2328`
Grouped report: `Docs/researches/groups/group-003598-08c7815d2328_research.md`

## `sources/bpf-next/fs/jffs2/summary.c`
- Purpose: manage summary collection, summary parsing on mount, and summary node emission when closing a writable eraseblock.
- Important symbols: `jffs2_sum_init()`, `jffs2_sum_exit()`, `jffs2_sum_add_*_mem()`, `jffs2_sum_add_kvec()`, `jffs2_sum_scan_sumnode()`, `jffs2_sum_process_sum_data()`, `jffs2_sum_write_sumnode()`, `jffs2_sum_write_data()`.
- Key behavior: builds in-memory linked lists of compact per-node summary records, serializes them into `sum_buf`, appends a marker, and can reconstruct node refs/dirents/xattrs from the summary without full eraseblock scanning.
- Dependencies: summary ABI from `summary.h`, scan-time inode-cache helpers, write paths (`writev.c` / `wbuf.c`), mount-time scanning, and MTD write wrappers.
- Integration role: performance optimization spanning both mount and write paths. Writers feed summary collection; scanners prefer summary replay when valid.
- Risks: summary must mirror on-flash node layout precisely; unsupported node types disable or invalidate summary collection; failure handling intentionally falls back to full scan, so reset/accounting paths must be correct. The `__must_hold(&c->erase_completion_block)` annotation name differs from the lock name used elsewhere in this file and is worth verifying in the surrounding declarations.
- Study notes: separate “collection API” from “scan replay” and “writeout”; `sum_link_node_ref()` is the key bridge because summaries do not explicitly encode dirty gaps.
