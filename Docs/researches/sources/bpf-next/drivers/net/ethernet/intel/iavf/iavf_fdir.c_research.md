# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_fdir.c

Source group: `group-002492-aa974734c119`
Grouped report: `Docs/researches/groups/group-002492-aa974734c119_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_fdir.c`
- Purpose: implements Flow Director filter validation, translation from VF-side filter structs into virtchnl protocol-header messages, duplicate detection, logging, and filter list add/delete state handling.
- Important symbols:
  - `iavf_validate_fdir_fltr_masks()`: enforces “all-or-nothing” masks for Ethernet/IP/L4 fields; partial masks are rejected with `-EOPNOTSUPP`.
  - Header builders: `iavf_fill_fdir_eth_hdr`, `iavf_fill_fdir_ip4_hdr`, `iavf_fill_fdir_ip6_hdr`, `iavf_fill_fdir_{tcp,udp,sctp,ah,esp,l4}_hdr`.
  - Flex-payload protocol support: `iavf_fill_fdir_gtpu_hdr`, `iavf_fill_fdir_pfcp_hdr`, `iavf_fill_fdir_nat_t_esp_hdr`, dispatched by `iavf_fill_fdir_udp_flex_pay_hdr`.
  - `iavf_fill_fdir_add_msg()`: top-level serializer into `struct virtchnl_fdir_add`.
  - List/state helpers: `iavf_fdir_is_dup_fltr`, `iavf_find_fdir_fltr`, `iavf_fdir_add_fltr`, `iavf_fdir_del_fltr`.
- Dependencies/configuration:
  - Depends on `struct iavf_fdir_fltr` and state enums from `iavf_fdir.h`, plus virtchnl protocol-header/action macros and types from `iavf.h` / virtchnl headers.
  - Uses adapter-owned `fdir_list_head`, `fdir_fltr_lock`, `link_up`, and AQ scheduling via `iavf_schedule_aq_request()`.
- Integration role:
  - This is the serialization/queueing layer beneath ethtool and TC U32 rule creation.
  - It prepares PF-facing ABI objects (`virtchnl_fdir_add`) and maintains VF-local lifecycle state until AQ completions reconcile the list.
- Risks:
  - Duplicate detection compares `flow_type`, `eth_data`, `ip_data`, and `ext_data`, but not masks or action/queue; distinct masked rules with identical match values can be treated as duplicates.
  - `iavf_fill_fdir_add_msg()` combines helper return values with bitwise `|`, so both helpers execute even if the first fails; error provenance is also collapsed.
  - Flex-word parsing is narrow: only 2 words, only specific offsets, and protocol-specific assumptions about UDP payload layout.
  - Non-IP Ethernet filters explicitly reject `ETH_P_IP` and `ETH_P_IPV6` at L2.
- Study notes:
  - The code makes PF parser expectations explicit: packet parsing starts at MAC, UDP header fields may be ignored for certain encapsulations, and raw-vs-parsed FDIR rules are distinguished by `proto_hdrs.count`.
  - State transitions (`ADD_REQUEST`, `DEL_REQUEST`, `INACTIVE`, etc.) matter as much as match fields; follow them with `iavf_main.c` reset/down/up flows.
