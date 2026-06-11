# Research: sources/bpf-next/net/psp/psp_main.c

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/psp/psp_main.c`
Purpose: core PSP device registry, device lifecycle, key-size helper, and datapath header encapsulation/decapsulation helpers.

Important symbols/configuration:
- Global device registry uses `DEFINE_XARRAY_ALLOC1(psp_devs)` with `psp_devs_lock`.
- `psp_dev_create()` allocates/registers a device, validates driver ops/caps, assigns a cyclic 16-bit ID, notifies netlink, and publishes `netdev->psp_dev`.
- `psp_dev_unregister()` withdraws a device, notifies netlink, clears it from the xarray without immediate free, tears down associations, and drops the final reference.
- `psp_key_size()` maps visible PSP versions to key lengths.
- `psp_dev_encapsulate()` prepends UDP+PSP headers around a TCP packet and rewrites outer IPv4/IPv6 headers.
- `psp_dev_rcv()` validates and strips authenticated UDP+PSP encapsulation, records PSP metadata in `SKB_EXT_PSP`, rewrites outer IP headers back to the carried protocol, and optionally strips the ICV trailer.

Dependencies:
- Uses `psp_nl_family` from generated code, skb extensions, xarray/RCU/refcount infrastructure, IPv4/IPv6/UDP helpers, and PSP public header definitions.

Integration role:
- Core runtime for PSP-capable devices; drivers call into creation/unregister APIs and datapath helpers, while control plane uses the shared xarray/netlink state.

Risks:
- Encapsulation/decapsulation rewrites packet headers in place; header-length accounting must stay exact across VLAN/L2/L3 variations.
- `psp_dev_rcv()` assumes authenticated packets and does not support `CHECKSUM_COMPLETE` adjustment.
- Device unregister deliberately leaves the struct alive after xarray removal to avoid ID reuse races with outstanding refs.

Study notes:
- The locking comment near the top is important: global xarray lock first, then per-device lock.
- `psp_dev_rcv()` is the key datapath routine; trace the sequence of `pskb_may_pull`, metadata extension attach, header length calculation, and `memmove`/`skb_pull`.
