# Research: sources/bpf-next/net/core/devmem.h

Source group: `group-004047-d4c5390065c8`
Grouped report: `Docs/researches/groups/group-004047-d4c5390065c8_research.md`

## `sources/bpf-next/net/core/devmem.h`
- Purpose: internal header defining the dma-buf/netdev device-memory binding object and the exported helper surface used by the rest of `net/core`.
- Important symbols: `struct net_devmem_dmabuf_binding`; inline helpers to derive a binding from a `net_iov`, get binding IDs, compute virtual addresses, and manipulate the `percpu_ref`; declarations for bind/unbind/lookup/allocation APIs.
- Configuration gate: under `CONFIG_NET_DEVMEM`, the full API is available. Otherwise the header provides stubbed no-op or `-EOPNOTSUPP` versions so callers can compile cleanly without feature support.
- Integration role: pairs with `devmem.c` and exposes the provider-facing primitives needed by queue/memory-provider code, netlink handlers, and TX/RX users of `net_iov`.
- Dependencies: `netmem.h` and `netdev_netlink.h` provide the `net_iov`, `net_iov_area`, and netlink socket types the binding API is built around.
- Risks/study notes: comments clearly define lifetime rules: the user, page pools, and in-flight `net_iov` users all contribute refs. The `binding->dev` field is explicitly mutex-protected in the struct comment, which matches the uninstall path in `devmem.c`.
