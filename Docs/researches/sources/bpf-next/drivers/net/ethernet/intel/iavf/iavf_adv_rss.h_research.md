# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adv_rss.h

Source group: `group-002491-117028198ecd`
Grouped report: `Docs/researches/groups/group-002491-117028198ecd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adv_rss.h`
- Purpose: advanced RSS state and bitmask definitions for the VF driver.
- Important symbols: `enum iavf_adv_rss_state_t`, packet-header bit definitions (`IPV4`, `IPV6`, `TCP`, `UDP`, `SCTP`, GTP variants), hash-field bit positions, and `struct iavf_adv_rss` which stores requested state plus the prebuilt `virtchnl_rss_cfg`.
- Dependencies/config: designed so hash-field enums fit in 64 bits; declares helpers implemented in `iavf_adv_rss.c`.
- Integration role: provides the VF’s internal representation of advanced RSS rules before they are pushed to the PF via virtchnl.
- Risks: packet-header and hash-field masks are an API surface between ethtool-facing logic and the virtchnl serializer; adding new fields must preserve the 64-bit budget and consistent mask semantics.
- Study notes: this header is the Rosetta stone for reading the serializer in `iavf_adv_rss.c`.
