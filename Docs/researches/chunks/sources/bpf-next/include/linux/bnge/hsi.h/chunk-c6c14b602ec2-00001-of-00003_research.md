## `sources/bpf-next/include/linux/bnge/hsi.h`

**Purpose:** Generated Broadcom BNGE HSI/HWRM interface header. It defines firmware command and completion ABIs: fixed-size request/response structs, little-endian wire fields, command IDs, return codes, TLV envelope metadata, async event formats, function/resource configuration commands, backing-store descriptors, PTP controls, and port PHY/MAC configuration layouts.

**Important symbols and configuration:**
- Core HWRM framing: `struct hwrm_cmd_hdr`, `struct hwrm_resp_hdr`, generic `struct input`, `struct output`, `struct hwrm_short_input`.
- TLV support: `struct tlv`, `CMD_DISCR_TLV_ENCAP`, `TLV_TYPE_*`, `TLV_FLAGS_MORE`, `TLV_FLAGS_REQUIRED`.
- Command namespace: `struct cmd_nums` contains many `HWRM_*` request IDs, including function, port, queue, CFA, firmware, manufacturing, TF/TFC, debug, and NVM commands.
- Error ABI: `struct ret_codes`, `struct hwrm_err_output`, command-specific error structs such as `hwrm_func_cfg_cmd_err`, `hwrm_port_phy_cfg_cmd_err`.
- Version constants: `HWRM_VERSION_MAJOR 1`, `HWRM_VERSION_MINOR 15`, `HWRM_VERSION_UPDATE 1`, `HWRM_VERSION_RSVD 1`, `HWRM_VERSION_STR "1.15.1.1"`.
- Completion/event formats: `hwrm_cmpl`, forwarded request/response completions, generic `hwrm_async_event_cmpl`, and specialized async event structs for link changes, reset, error recovery, VF config, PTP/PHC/PPS, debug buffer production, and error reports.
- Function management: reset, FID query, VF alloc/free/config, function capabilities/config/query/stats, driver register/unregister/query-version, buffer registration, resource caps/config.
- Backing store ABI: legacy `hwrm_func_backing_store_*` and v2 per-type config/query/caps structs, including split-entry helper structs and page-directory/PBL-level/page-size fields.
- Timing/PTP: pin query/config, PTP config/query/ext config, PPS timestamp and PHC update events.
- Port control: visible PHY config/query and start of MAC config. PHY definitions include legacy speeds plus PAM4/56G/112G encodings up to 800G.

**Dependencies:** Uses Linux fixed-width endian typedefs such as `__le16`, `__le32`, `__le64`, `__be16`, `__be32`, `__s32`, and `u8`. This header depends on those being defined by surrounding kernel include context. No functions are defined in this chunk; it is pure ABI data declarations and preprocessor constants.

**Integration role:** Driver code can include this header to build DMA/request buffers sent to firmware and parse firmware responses/completions. The struct comments give expected ABI sizes, making field order, padding, and endian handling central to correctness. Most requests share the standard first 16-byte HWRM header fields: `req_type`, `cmpl_ring`, `seq_id`, `target_id`, `resp_addr`.

**Risks:**
- The file is explicitly generated: local edits would be fragile and likely overwritten.
- ABI structs are not annotated with packing in the visible chunk; correctness depends on compiler/kernel ABI assumptions matching the generated layout.
- Endian fields must be converted by users; direct arithmetic/comparison on `__le*` or `__be*` fields is risky.
- Many bitfields are encoded as masks/shifts in scalar fields, not C bitfields; callers must mask and shift consistently.
- The chunk is partial and ends mid-definition in `hwrm_port_mac_cfg_input` at `PORT_MAC_CFG_REQ_PTP_LOAD_CONTROL_LAST`, so downstream MAC config details are unavailable here.

**Study notes:** Read this as a firmware contract, not normal application data modeling. Group structs by command pair: `*_input`, `*_output`, optional `*_cmd_err`. Pay attention to `valid` bytes at response tails, `resp_len`, max lengths (`HWRM_MAX_REQ_LEN`, `HWRM_MAX_RESP_LEN`), feature flags from `hwrm_ver_get_output` and `hwrm_func_qcaps_output`, and capability-gated newer flows such as backing-store v2, doorbell pacing, KTLS/QUIC key contexts, RoCE VF resources, and high-speed PHY/PAM4 support.
