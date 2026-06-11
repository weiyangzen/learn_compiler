## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:**  
This is generated ABIXML test data for libabigail, apparently the “new” side of a `test-diff-suppr` case. The visible chunk records ABI-relevant declarations extracted from Android common-mainline Linux kernel networking sources. It is not handwritten application logic; its value is as a precise type/symbol corpus for ABI diffing and suppression behavior.

**Important ABI Content Visible:**

- Multiple `<abi-instr>` blocks for kernel network translation units:
  - `net/core/flow_dissector.c`
  - `net/core/sysctl_net_core.c`
  - `net/core/dev.c`
  - `net/core/ethtool.c`
  - `net/core/dev_addr_lists.c`
  - `net/core/dst.c`, partially visible
- Each block records exported variables/functions with `elf-symbol-id`, source `filepath`, line/column, visibility, binding, parameter types, and return types.
- Type declarations are heavily cross-linked by `type-id-*`, including structs, unions, enums, typedefs, pointers, qualified types, arrays, and function types.
- Layout-sensitive records include exact `size-in-bits` and `layout-offset-in-bits`, making this file ABI/binary-tooling relevant.

**Notable Symbols and Types:**

- `flow_dissector.c`:
  - Globals: `flow_keys_dissector`, `flow_keys_basic_dissector`.
  - Functions: `skb_flow_dissector_init`, `__skb_flow_get_ports`, `skb_flow_dissect_meta`, `skb_flow_dissect_ct`, `__skb_flow_dissect`, `flow_hash_from_keys`, `make_flow_keys_digest`, `__skb_get_hash`, `skb_get_hash_perturb`, `__get_hash_from_flowi6`.
  - Types: `flow_keys`, `flow_dissector_key_*`, `flow_keys_digest`, anonymous unions/structs for ports and addresses.
- `dev.c`:
  - Large exported networking device API surface: device lookup, registration, notifier, NAPI, transmit/receive, GRO/GSO, XDP, upper/lower device relationships, MTU/address/state changes, stats, allocation/freeing.
  - Globals: `dev_base_lock`, `netdev_max_backlog`, `softnet_data`, `xps_needed`, `xps_rxqs_needed`, `rps_sock_flow_table`, `rps_cpu_mask`, `rps_needed`, `rfs_needed`.
  - Important layout types: `in_device`, `in_ifaddr`, `softnet_data`, `sd_flow_limit`, `packet_type`, `packet_offload`, `offload_callbacks`, `netdev_bonding_info`.
  - Enums: `netdev_cmd`, `skb_free_reason`, `gro_result`.
- `ethtool.c`:
  - Exported helper/API functions: `ethtool_op_get_link`, `ethtool_op_get_ts_info`, `__ethtool_get_link_ksettings`, link-mode conversion helpers, `netdev_rss_key_fill`, `ethtool_rx_flow_rule_create`, `ethtool_rx_flow_rule_destroy`.
  - Flow offload ABI types: `flow_rule`, `flow_match`, `flow_action`, `flow_action_entry`, `flow_action_id`, `flow_action_mangle_base`, and many anonymous action payload structs.
- `dev_addr_lists.c`:
  - Address-list management APIs for device, unicast, and multicast addresses: `dev_addr_add/del/init/flush`, `dev_uc_*`, `dev_mc_*`, and lower-level `__hw_addr_*` sync/unsync helpers.
  - Function pointer types model sync/unsync callback signatures.
- `dst.c`:
  - Destination-cache and metadata destination ABI starts here.
  - Visible symbols include `dst_default_metrics`, `dst_alloc`, `dst_init`, `dst_destroy`, `dst_release`, `dst_release_immediate`, `dst_dev_put`, `dst_cow_metrics_generic`, `metadata_dst_alloc`, `metadata_dst_free`.
  - Types include `metadata_dst`, `metadata_type`, `ip_tunnel_key`, `dst_cache`, `hw_port_info`.

**Dependencies and Integration Role:**

- The XML depends on stable internal consistency of `type-id-*` references. Functions and variables only become meaningful by resolving their parameter/return/member type IDs elsewhere in the same XML.
- Source paths show this ABI snapshot comes from Linux kernel networking headers and C files under `/ws/android/kernel/aosp/common-mainline/common/...`.
- In libabigail tests, this file likely feeds ABI comparison tooling as one side of a diff. The `elf-symbol-id` attributes connect declarations to binary symbols, while source paths and layout data let the tool report structural/type changes.

**Risks / Fragile Areas:**

- Anonymous structs/unions are numbered, e.g. `__anonymous_struct__14`, `__anonymous_union__10`; changes in debug-info emission or declaration ordering can alter names/IDs without a semantic ABI change.
- Layout data is highly sensitive: member offsets, bitfield-like offsets, flexible/infinite arrays, pointer sizes, and enum values must remain consistent with the target compiler/debug info.
- This chunk begins and ends mid-document, so the surrounding XML root, earlier type definitions, and the tail of `metadata_dst_alloc` are unavailable here.
- Manual edits would be risky. A missing or mismatched `type-id` reference could invalidate the ABI corpus or change test behavior unrelated to the intended suppression case.
- Source paths are absolute build paths; tests depending on path matching or suppression rules may be sensitive to these strings.

**Study Notes:**

- Read this as an ABI graph, not source code. Start from exported symbols, then follow `type-id` references into struct/union/enum declarations.
- For ABI-diff work, prioritize exported function signatures, exported variables, struct sizes, member offsets, enum values, pointer qualification, and anonymous aggregate layout.
- The visible data is concentrated in Linux networking core APIs, especially packet flow dissection, network device lifecycle, ethtool flow rules, address lists, and destination metadata/cache handling.
