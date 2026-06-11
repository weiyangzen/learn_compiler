# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_common.c

Source group: `group-002491-117028198ecd`
Grouped report: `Docs/researches/groups/group-002491-117028198ecd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_common.c`
- Purpose: mixed common helpers for status/debug strings, AQ debug dumping, queue-shutdown AQ command construction, RSS key/LUT AQ wrappers, PF message sending, and VF hardware-config parsing from PF resources.
- Important symbols: `iavf_stat_str()`, `iavf_debug_aq()`, `iavf_check_asq_alive()`, `iavf_aq_queue_shutdown()`, `iavf_aq_set_rss_lut()`, `iavf_aq_set_rss_key()`, `iavf_aq_send_msg_to_pf()`, and `iavf_vf_parse_hw_config()`.
- Dependencies/config: uses `virtchnl_vf_resource`, `bitfield.h` `FIELD_PREP`, AQ command structs/opcodes, and hardware register checks; `iavf_aq_send_msg_to_pf()` defaults to async virtchnl sends unless caller overrides details.
- Integration role: sits above raw AQ transport but below higher-level VF state machines; especially important for PF messaging and translating PF-provided resources into `iavf_hw` capability fields and permanent MAC address.
- Risks: AQ debug paths expose raw descriptor/buffer contents, so they are valuable for diagnosis but tightly coupled to descriptor layout; `iavf_vf_parse_hw_config()` assumes VSI 0..N resource payloads are trustworthy and scans them for SR-IOV VSI defaults.
- Study notes: this file is a good bridge between the generic AQ layer and higher-level virtchnl logic; read it after `iavf_adminq.c` to see how real commands are packaged.
