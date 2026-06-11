# Research: sources/bpf-next/include/xen/interface/io/fbif.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/io/fbif.h`
Purpose: older Xen virtual framebuffer ABI based on a shared page with fixed-size event slots and a page-directory array. Important symbols are `XENFB_TYPE_UPDATE`, `XENFB_TYPE_RESIZE`, `union xenfb_{out,in}_event`, ring-offset macros, and `struct xenfb_page`; integration role is a simple framebuffer protocol, distinct from the richer `displif` path. Risks/study notes: event size is fixed at `40` bytes, no inbound events are currently defined, the `pd[256]` page-directory capacity depends on `unsigned long` width, and `__KERNEL__` defaults (`XENFB_WIDTH`, etc.) are explicitly called a wart.
