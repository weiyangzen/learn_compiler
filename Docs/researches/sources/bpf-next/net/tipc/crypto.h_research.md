# Research: sources/bpf-next/net/tipc/crypto.h

Source group: `group-004149-c024881aa93f`
Grouped report: `Docs/researches/groups/group-004149-c024881aa93f_research.md`

## `sources/bpf-next/net/tipc/crypto.h`
- Purpose: public crypto interface and on-wire encrypted-header definition for TIPC.
- Important symbols/config: `TIPC_EVERSION`, AES-GCM constants, crypto modes `CLUSTER_KEY` and `PER_NODE_KEY`, `struct tipc_ehdr`, `EHDR_SIZE/EHDR_CFG_SIZE/EMSG_OVERHEAD`, and inline helpers for `msg_key_gen` and `msg_key_mode`.
- Dependencies/integration: gated by `CONFIG_TIPC_CRYPTO`; included by link/path code so payload sizing and protocol parsing can account for crypto overhead and `MSG_CRYPTO` control messages.
- Risks: `struct tipc_ehdr` is bitfield/endian sensitive and part of the wire ABI; any layout drift breaks interoperability.
- Study notes: header word 0 multiplexes sender/receiver key state, keepalive, master-key, and “no RX key” hints; LINK_CONFIG uses node ID instead of address in the trailing union.
