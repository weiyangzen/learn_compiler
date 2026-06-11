# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adv_rss.c

Source group: `group-002491-117028198ecd`
Grouped report: `Docs/researches/groups/group-002491-117028198ecd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adv_rss.c`
- Purpose: helper logic for advanced RSS configuration messages sent over virtchnl.
- Important symbols: `iavf_fill_adv_rss_cfg_msg()` builds `virtchnl_rss_cfg` protocol-header sequences; `iavf_fill_adv_rss_*_hdr()` encode per-protocol field selections; `iavf_fill_adv_rss_gtp_hdr()` handles GTP variants; `iavf_find_adv_rss_cfg_by_hdrs()` and `iavf_print_adv_rss_cfg()` manage/report cached configs.
- Dependencies/config: depends on `virtchnl_proto_hdr` macros and the bit definitions from `iavf_adv_rss.h`; uses `dev_info` for human-readable logging of configured hash fields.
- Integration role: bridges ethtool/user-requested advanced RSS policy into the serialized virtchnl configuration format the PF understands.
- Risks: only certain header combinations are supported; GTP handling mutates the protocol-header count and appends implied IPv4 headers for some modes, so off-by-one/header-order mistakes would be easy if extended.
- Study notes: treat this as a serializer from local bitmasks to virtchnl protocol-header arrays; the key concept is that `packet_hdrs` chooses protocol layers while `hash_flds` chooses which fields within those layers participate in hashing.
