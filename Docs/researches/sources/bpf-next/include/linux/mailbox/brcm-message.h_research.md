# Research: sources/bpf-next/include/linux/mailbox/brcm-message.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/mailbox/brcm-message.h`
- Purpose: common message definitions for Broadcom mailbox clients/controllers across SoCs.
- Important symbols: `enum brcm_message_type`, `struct brcm_sba_command`, and polymorphic `struct brcm_message` with batch/SPU/SBA unions plus `ctx` and `error`.
- Dependencies/integration: uses DMA addresses and scatterlists; supports batching, crypto/SPU-style transfers, and SBA command submission.
- Risks/study notes: union contents are type-tagged by `type`; several fields are DMA-facing pointers/addresses, so controller/client must agree on mapping and ownership.
