# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen1_defines.h

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen1_defines.h`
- Purpose: wire-format constants and packet structure definitions for HFI gen1.
- Important symbols/config: command/message/property IDs, buffer flags/types, rate-control constants, and all packet structs used in gen1 command/response files.
- Dependencies/integration: this file is the ABI contract for gen1 packet layout.
- Risks/study notes: structure sizes directly drive `hdr.size` validation and queue serialization, so padding/field changes would be protocol-breaking.
