# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_ubuf.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_ubuf.c`
- Purpose: wraps pinned user pages as exportable dma-bufs for BO creation from userspace VA lists or dma-buf FDs.
- Key symbols/config: `amdxdna_ubuf_priv`, dma-buf ops (`map`, `unmap`, `mmap`, `vmap`, `release`), and `amdxdna_get_ubuf()`.
- Dependencies/integration: used by GEM BO creation when `args->vaddr` encodes a VA table; relies on `pin_user_pages_fast()` and memlock accounting.
- Risks/study notes: long-term writable GUP pins are expensive and policy-sensitive; error path sets generic `-ENOMEM` for partial pin failures; mmap faults insert PFNs directly from pinned pages.
