# Research: sources/bpf-next/include/linux/soc/qcom/apr.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/qcom/apr.h`
- Purpose: core public API and packet format definitions for Qualcomm APR/GPR messaging bus.
- Important symbols: APR/GPR header structs, packed wire formats, message-type/version macros, response payload structs, `struct apr_device`, `struct apr_driver`, registration helpers, and send/port-allocation APIs.
- Dependencies/integration: tied to a custom `aprbus`, `dt-bindings` service/domain IDs, and device-driver model integration. GPR port callbacks carry per-port private data and lock state.
- Risks/study notes: wire structs use packed bitfields and mixed-width fields, so layout assumptions are compiler/endianness sensitive. The APR/GPR split is visible but co-located, so users must choose the correct header family.
