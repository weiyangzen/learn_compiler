# Research: sources/bpf-next/drivers/hv/hv_kvp.c

Source group: `group-001875-a2685a2a76a1`
Grouped report: `Docs/researches/groups/group-001875-a2685a2a76a1_research.md`

## `sources/bpf-next/drivers/hv/hv_kvp.c`
- Purpose: Key-Value Pair integration service driver that receives host KVP requests over VMBus, translates data/encodings, forwards requests to a userspace daemon via `hvutil_transport`, and returns responses to the host.
- Key symbols/config: version arrays `kvp_versions[]` and `fw_versions[]`; global serialized `kvp_transaction`; daemon registration state `dm_reg_value`; work items `kvp_timeout_work`, `kvp_host_handshake_work`, `kvp_sendkey_work`; conversion helpers `process_ib_ipinfo()`/`process_ob_ipinfo()`.
- Dependencies/integration/risk/study notes: tightly coupled to `hv_util.c` service wiring and `hv_utils_transport.*`; protocol correctness relies on the host’s single-outstanding-transaction model and this driver’s serialized state machine, so timeout/reset paths and utf16/utf8 conversions are the main study points.
