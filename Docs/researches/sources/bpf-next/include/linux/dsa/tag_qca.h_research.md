# Research: sources/bpf-next/include/linux/dsa/tag_qca.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dsa/tag_qca.h`
Qualcomm/Atheros DSA tag and management-packet helper header. It defines RX/TX header bit masks, management packet geometry, packed pseudo-Ethernet headers (`qca_mgmt_ethhdr`, `mib_ethhdr`), MDIO command enum, and tagger callback hooks for register-ack and MIB autocast handling. Dependencies are basic types plus forward-declared DSA/skbuff types; integration role is the wire-format contract for both ordinary tagged traffic and in-band management over Ethernet. Risks/study notes: field definitions are very low level, packet lengths/check-code values are magic ABI, and packed structs imply exact on-wire layout requirements.
