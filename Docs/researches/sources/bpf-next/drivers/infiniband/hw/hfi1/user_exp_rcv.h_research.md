# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/user_exp_rcv.h

Source group: `group-001986-ddc6f067156c`
Grouped report: `Docs/researches/groups/group-001986-ddc6f067156c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/user_exp_rcv.h`
- Purpose: declares the userspace expected-receive data structures and public entry points used by the caching/invalidating code.
- Important symbols: `struct tid_pageset`, `struct tid_user_buf`, `struct tid_rb_node`, `num_user_pages()`, `mm_from_tid_node()`, and the exported setup/clear/invalid/free/init functions.
- Dependencies: `hfi.h`, `exp_rcv.h`, MMU interval notifiers, `struct tid_group`, DMA/page types, and file/context types supplied by HFI1 core headers.
- Integration role: shared contract between the implementation in `user_exp_rcv.c` and the rest of the HFI1 userspace path.
- Risks/study notes: `tid_rb_node.pages[] __counted_by(npages)` makes the flexible array layout explicit; callers must keep `npages` accurate. `num_user_pages()` assumes `len > 0`, which matches the `.c` side validation.
