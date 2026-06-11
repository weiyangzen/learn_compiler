# Research: sources/bpf-next/net/802/psnap.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/802/psnap.c`
- Purpose: SNAP data-link layer registration and demux on top of LLC SAP `0xAA`.
- Important symbols: global `snap_list`, `snap_sap`, `find_snap_client()`, `snap_rcv()`, `snap_request()`, exported `register_snap_client()` / `unregister_snap_client()`.
- Dependencies: LLC SAP APIs, datalink abstraction from `<net/datalink.h>`, RCU list walking.
- Integration role: protocols register a 5-byte SNAP descriptor and callback; incoming SNAP frames are matched and forwarded, outgoing packets prepend the 5-byte SNAP header then send through LLC.
- Risks: only exact 5-byte descriptor matches are supported. Unknown SNAP frames are dropped. Lifetime safety relies on RCU plus `synchronize_net()` on unregister.
- Study notes: `header_length = 5 + 3` encodes SNAP plus 802.2 LLC header size for clients.
