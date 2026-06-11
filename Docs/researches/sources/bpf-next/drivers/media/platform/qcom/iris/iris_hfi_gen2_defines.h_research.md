# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_defines.h

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_defines.h`
- Purpose: constants/enums for HFI gen2 commands, properties, errors, information codes, color/buffer/codec types, and firmware/host flags.
- Important symbols/config: `HFI_CMD_*`, `HFI_PROP_*`, `enum hfi_rate_control`, `enum hfi_buffer_type`, and firmware flag enums used by response parsing.
- Dependencies/integration: shared by gen2 packet construction and response decoding.
- Risks/study notes: the protocol is much more property-centric than gen1; numeric IDs are the ABI and must match firmware exactly.
