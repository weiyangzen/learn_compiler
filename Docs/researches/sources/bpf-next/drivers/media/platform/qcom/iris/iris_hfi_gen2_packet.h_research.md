# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_packet.h

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_packet.h`
- Purpose: defines the gen2 on-wire header, packet, and buffer structs plus packet-builder prototypes.
- Important symbols/config: `struct iris_hfi_header`, `struct iris_hfi_packet`, `struct iris_hfi_buffer`.
- Dependencies/integration: used directly for queue I/O and response validation.
- Risks/study notes: field comments document the ABI constraints, especially 4K base alignment and decoder bitstream offset rules; these comments are important for understanding `iris_hfi_gen2_get_buffer()` behavior.
