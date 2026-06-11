# Research: sources/bpf-next/drivers/net/ovpn/socket.h

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/socket.h`
**Purpose:** public definition of `struct ovpn_socket` and its constructor/destructor API. **Important symbols/config:** unionized ownership (`ovpn+dev_tracker` for UDP, `peer` for TCP), `sk`, `refcount`, and work items. **Dependencies/integration:** included by peer/tcp/udp code. **Risks/study notes:** the union makes protocol assumptions explicit; callers must know whether the socket is per-instance or per-peer.
