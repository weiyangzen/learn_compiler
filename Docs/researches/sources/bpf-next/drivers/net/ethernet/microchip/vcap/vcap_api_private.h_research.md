# Research: sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_private.h

Source group: `group-002596-b550f79cd70d`
Grouped report: `Docs/researches/groups/group-002596-b550f79cd70d_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_private.h`
- Purpose: internal header shared by the core API, debugfs layer, and KUnit tests.
- Important symbols: `to_intrule()` is the central cast from public `struct vcap_rule *` to private `struct vcap_rule_internal *`; `struct vcap_rule_internal` adds hardware/admin pointers, geometry, address, counter metadata, and state; `struct vcap_stream_iter` carries bitstream traversal state; `enum vcap_rule_state` defines HW residency semantics.
- Dependencies: layers the private types on top of the public core/client headers.
- Integration role: exposes just enough of the implementation to let adjacent modules decode rules, inspect internals, and call shared helpers without making those details part of the public client API.
- Risks: `to_intrule()` assumes every `struct vcap_rule *` originated from this API’s allocation/duplication path; violating that assumption would corrupt memory. Many private helpers are shared across modules, so iterator/keyset semantics are coupled tightly to this header.
- Study notes: if tracing control flow, `vcap_rule_internal` is the real state carrier; the public `vcap_rule` is only its first member for embedding and API exposure.
