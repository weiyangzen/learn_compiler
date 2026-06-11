# Research: sources/bpf-next/net/xdp/xdp_umem.h

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/xdp/xdp_umem.h`
- Purpose: minimal UMEM public header for this subtree.
- Important symbols/config: exports `xdp_get_umem()`, `xdp_put_umem()`, and `xdp_umem_create()`.
- Dependencies/integration: includes `net/xdp_sock_drv.h` for `struct xdp_umem`.
- Risks/study notes: interface is intentionally narrow; most UMEM internals stay in the C file or external core headers.
