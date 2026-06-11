# Research: sources/bpf-next/net/dsa/tag_qca.c

Source group: `group-004057-e9ff3abfef0a`
Grouped report: `Docs/researches/groups/group-004057-e9ff3abfef0a_research.md`

## `sources/bpf-next/net/dsa/tag_qca.c`
Purpose: QCA8K DSA tagger handling regular data packets plus management/MIB autocast packets delivered over the same header format.

Important symbols/configuration: `qca_tag_xmit()` inserts `QCA_HDR_LEN` after source MAC with version, `FROM_CPU`, and destination-port mask. RX validates version, branches on packet type: register-read/write ACK packets invoke `rw_reg_ack_handler`, MIB packets invoke `mib_autocast_handler`, and ordinary packets resolve source port and strip the tag. `qca_tag_connect()/disconnect()` allocate/free `struct qca_tagger_data` in `ds->tagger_data`.

Dependencies/integration: uses public QCA tag definitions from `<linux/dsa/tag_qca.h>` and switch-specific callbacks stored in `tagger_data`.

Risks: management/MIB packets are consumed internally and never reach the normal data path; this requires switch-driver cooperation to populate handlers. Data RX path does not set offload_fwd_mark, so forwarding semantics are left implicit.

Study notes: important example where `tagger_data` is used for sideband management transport, not just TX worker state.
