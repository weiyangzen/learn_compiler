# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_fdir.h

Source group: `group-002492-aa974734c119`
Grouped report: `Docs/researches/groups/group-002492-aa974734c119_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_fdir.h`
- Purpose: declares Flow Director state, match/data structures, and public helper APIs shared across the driver.
- Important symbols:
  - `enum iavf_fdir_fltr_state_t`: lifecycle model for add/delete/disable/inactive/active states, including PF-request and PF-pending phases.
  - `enum iavf_fdir_flow_type`: VF-internal normalized flow taxonomy for IPv4/IPv6 TCP/UDP/SCTP/AH/ESP/OTHER and non-IP L2.
  - `IAVF_FLEX_WORD_NUM`: hard limit of 2 user-defined flex words, matching ethtool `m_ext.data[2]`.
  - `struct iavf_fdir_fltr`: central per-rule object containing masks/data, flex data, action, rule identifiers (`loc`, `cls_u32_handle`), queue, and embedded `virtchnl_fdir_add` message.
  - `iavf_is_raw_fdir()`: treats rules with zero `proto_hdrs.count` as “raw” TC-U32-origin filters.
- Dependencies/configuration:
  - Relies on kernel list infrastructure, `struct in6_addr`, virtchnl action/message types, and driver-private adapter definition.
- Integration role:
  - Serves as the common contract between ethtool rule parsing, TC U32 raw rule building, FDIR AQ processing, reset restore/disable logic, and PF completion handling.
- Risks:
  - `struct iavf_fdir_fltr` mixes user intent, runtime state, and serialized PF message in one object; callers must keep those representations consistent.
  - `iavf_is_raw_fdir()` keys off `proto_hdrs.count`, so any future path that forgets to populate headers could accidentally classify a parsed rule as raw.
- Study notes:
  - This header is the best entry point for understanding what information persists per filter and how raw TC-U32 rules differ from parsed ethtool rules.
