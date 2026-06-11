# Research: sources/bpf-next/drivers/net/ovpn/io.h

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ovpn/io.h`
Data-path header defining encapsulation headroom/tailroom sizing and exported I/O callbacks. `OVPN_HEAD_ROOM` aggregates protocol overhead for opcode, nonce, AEAD tag, transport header, and outer IP header; `OVPN_MAX_PADDING` and keepalive constants shape device MTU/headroom configuration in `main.c`. Integration is straightforward: used by device setup and crypto/I/O code. Study notes: this header encodes the tunnel framing budget that constrains `ovpn` device MTU.
