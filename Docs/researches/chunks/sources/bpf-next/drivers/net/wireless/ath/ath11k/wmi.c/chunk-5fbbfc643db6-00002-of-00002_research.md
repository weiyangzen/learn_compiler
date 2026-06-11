## `sources/bpf-next/drivers/net/wireless/ath/ath11k/wmi.c`

Partial view of ath11k WMI command construction and lifecycle glue. This chunk builds firmware TLV command buffers for debug logging, WMI attach/connect, WoWLAN, PNO, ARP/NS offload, GTK rekey offload, BIOS SAR/GEO tables, station keepalive, and 6 GHz regulatory capability checks.

Important symbols and flows:
- `ath11k_wmi_connect()`, `ath11k_wmi_attach()`, `ath11k_wmi_detach()`, `ath11k_wmi_pdev_attach()` manage WMI endpoint/pdev setup around `ab->wmi_ab`, `ab->htc.wmi_ep_count`, and hardware params.
- Most command functions allocate an skb with `ath11k_wmi_alloc_skb()`, fill a command struct TLV header using `FIELD_PREP(WMI_TLV_TAG, ...) | FIELD_PREP(WMI_TLV_LEN, ...)`, then submit via `ath11k_wmi_cmd_send()`.
- WoWLAN-related commands include `ath11k_wmi_wow_enable()`, `ath11k_wmi_wow_host_wakeup_ind()`, `ath11k_wmi_wow_add_wakeup_event()`, `ath11k_wmi_wow_add_pattern()`, `ath11k_wmi_wow_del_pattern()`, `ath11k_wmi_wow_config_pno()`.
- PNO start/stop generation is split into `ath11k_wmi_op_gen_config_pno_start()` and `_stop()`, then sent as `WMI_NETWORK_LIST_OFFLOAD_CONFIG_CMDID`.
- ARP/NS offload uses helpers `ath11k_wmi_fill_ns_offload()` and `ath11k_wmi_fill_arp_offload()` to append fixed and extended tuple arrays before `WMI_SET_ARP_NS_OFFLOAD_CMDID`.
- GTK offload commands use `GTK_OFFLOAD_ENABLE_OPCODE`, `GTK_OFFLOAD_DISABLE_OPCODE`, and `GTK_OFFLOAD_REQUEST_STATUS_OPCODE`.
- SAR/GEO table commands are BIOS-facing regulatory/power commands: `ath11k_wmi_pdev_set_bios_sar_table_param()` and `ath11k_wmi_pdev_set_bios_geo_table_param()`.
- `ath11k_wmi_supports_6ghz_cc_ext()` gates support on both `WMI_TLV_SERVICE_REG_CC_EXT_EVENT_SUPPORT` and `ar->supports_6ghz`.

Dependencies visible in this chunk:
- Linux networking/kernel primitives: `struct sk_buff`, `dev_kfree_skb()`, `memcpy()`, `memset()`, `roundup()`, `WARN_ON()`, `test_bit()`, `ether_addr_copy()`, `cpu_to_le64()`.
- ath11k local objects: `struct ath11k`, `struct ath11k_base`, `struct ath11k_vif`, `struct ath11k_pdev_wmi`, WMI command structs, hardware params, debug helpers.
- Firmware ABI constants: WMI command IDs, TLV tags, max tuple counts, WoW/PNO/GTK/SAR constants.
- Endianness/firmware transport handling via `ath11k_ce_byte_swap()` on byte arrays embedded in WMI payloads.

Integration role:
- This is firmware ABI marshalling code. It translates driver/mac80211 state into WMI TLV buffers consumed by ath11k firmware.
- The functions are likely called from suspend/resume, WoWLAN setup, scan offload, regulatory/SAR setup, vif offload configuration, and station keepalive paths.
- Correct length calculation and TLV ordering are critical because firmware parses these buffers directly.

Risks and sharp edges:
- Many functions do manual pointer arithmetic over skb data; malformed `len`, array counts, or TLV lengths can corrupt command layout.
- `ath11k_wmi_wow_add_pattern()` copies `pattern_len` into fixed buffers shown only as struct fields; visible code does not validate bounds.
- PNO start uses `pno->a_networks[0].channel_count` and channels, so callers must ensure at least one network exists.
- `ath11k_wmi_fill_ns_offload()` extended tuple count assumes `offload->ipv6_count > WMI_MAX_NS_OFFLOADS` when `ext` is true.
- Error ownership varies: some callers free skb on send failure, while most return `ath11k_wmi_cmd_send()` directly, implying send routine likely owns/free-handles skb behavior outside this chunk.
- `cmd->event_bitmap = (1 << event)` risks undefined or truncated behavior if `event` exceeds the bitmap width; no validation is visible here.

Study notes:
- Pay close attention to TLV header construction: every command uses `sizeof(struct) - TLV_HDR_SIZE` for the payload length.
- The byte-swap calls mark fields passed to firmware as transport-sensitive binary ABI, especially MACs, SSIDs, IPv6 addresses, GTK material, and pattern buffers.
- This chunk is useful for understanding how ath11k encodes WoWLAN and offload state into firmware commands, but caller-side validation and struct definitions are outside the visible prompt.
