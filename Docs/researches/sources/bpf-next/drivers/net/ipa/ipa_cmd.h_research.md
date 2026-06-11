# Research: sources/bpf-next/drivers/net/ipa/ipa_cmd.h

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_cmd.h`
- Purpose: Public interface for IPA immediate commands and command-channel pool management.
- Important symbols/configuration: `enum ipa_cmd_opcode`, validation/command-builder prototypes, pipeline clear helpers, and command transaction allocation/init APIs.
- Dependencies/integration: Consumed by `ipa_cmd.c` implementation and any IPA setup code that needs to enqueue immediate commands on the AP command endpoint.
- Risks: Opcodes are hardware-defined and version-sensitive in encoding even when enum values stay constant; API assumes caller already has valid IPA-local offsets, sizes, and DMA buffers.
- Study notes: `IPA_CMD_NONE` is intentionally used as a “normal data transfer” sentinel by the GSI transaction layer, which explains some mixed command/data logic in `gsi_trans.c`.
