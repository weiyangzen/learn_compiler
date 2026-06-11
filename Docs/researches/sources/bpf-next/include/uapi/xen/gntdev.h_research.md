# Research: sources/bpf-next/include/uapi/xen/gntdev.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/xen/gntdev.h`
Purpose: richer grant-mapping/copy/dmabuf ABI for `/dev/xen/gntdev`. It exposes mapping tables, offset lookup, unmap notifications, grant-copy segments, and dmabuf import/export; risks are multiple external Xen/kernel types (`grant_ref_t`, `domid_t`, `__user`), variable-length payloads, and nuanced lifetime rules across `mmap`, `munmap`, and ioctls.
