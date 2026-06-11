# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/virtchnl2.h

Source group: `group-002512-5974e1041793`
Grouped report: `Docs/researches/groups/group-002512-5974e1041793_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/virtchnl2.h`
- Purpose: wire-format ABI definition for virtchnl2 between the dataplane driver and control plane. It fixes opcode numbers, capability bits, enums, and packed/flexible structures, all in little-endian form.
- Important symbols/configuration: `enum virtchnl2_op` defines the protocol surface, including core queue/vport ops, RSS, vectors, events, stats, PTP, LAN memory region discovery, RDMA, loopback, MAC/promisc, and flow steering. `VIRTCHNL2_CHECK_STRUCT_LEN()` enforces structure sizes at compile time, making this header ABI-critical.
- Key data families: capability negotiation (`virtchnl2_get_capabilities`), vport creation (`virtchnl2_create_vport`), queue config (`virtchnl2_txq_info`, `virtchnl2_rxq_info` and config wrappers), queue/vector chunking (`virtchnl2_queue_*`, `virtchnl2_vector_*`), RSS state (`virtchnl2_rss_key`, `virtchnl2_rss_lut`, `virtchnl2_rss_hash`), events/stats, PTP capability and timestamp structs, MMIO memory region discovery, and flow-steering rule structures.
- Integration role: this header is the contract consumed directly by `idpf_virtchnl.c` and `idpf_virtchnl_ptp.c`. The driver-side helpers are essentially serializers/deserializers around these exact layouts and enum values.
- Dependencies: Linux endian types, `ETH_ALEN`, and compiler support for flexible arrays and packed/aligned structs. Internally it assumes all participants treat it as a frozen ABI.
- Risks: any field reordering, enum renumbering, or size mismatch breaks compatibility. Many structs carry nested flexible-array semantics and are decoded using `struct_size()` plus explicit reply-length checks; callers must preserve those patterns. Comments indicate some names/fields are reused across queue models or reserved for future use, so driver logic must interpret them contextually.
- Study notes: this file is best read as a protocol spec, not driver logic. Track which structs are request/response pairs and which fields are CP-populated vs. driver-populated; comments are unusually explicit about that.
