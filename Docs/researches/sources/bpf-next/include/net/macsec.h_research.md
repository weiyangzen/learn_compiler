# Research: sources/bpf-next/include/net/macsec.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/macsec.h`
Purpose: core MACsec data model and hardware-offload API surface. Important symbols include protocol constants (`MACSEC_TCI_*`, PN/SCI sizes), key/PN/salt types, SecY/SC/SA/stat structs, `macsec_context`, and `macsec_ops` callbacks for device/MAC/PHY offload management and stats retrieval. Dependencies include crypto AEAD, VLAN helpers, PHY/netdev types, and MACsec UAPI headers; integration role is shared state between software MACsec and accelerated drivers/PHYs. Risks/study notes: many fields are RCU/per-CPU/refcount protected, so correctness depends on external synchronization; `macsec_send_sci()` encodes subtle policy based on RX SC count and TX SC flags; offload code must respect whether `netdev` vs `phydev` is valid from `offload`.
