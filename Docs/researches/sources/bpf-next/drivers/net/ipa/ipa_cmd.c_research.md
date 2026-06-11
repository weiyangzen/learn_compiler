# Research: sources/bpf-next/drivers/net/ipa/ipa_cmd.c

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_cmd.c`
- Purpose: Immediate-command builder for issuing IPA control operations through the AP command TX GSI channel.
- Important symbols/configuration: Hardware payload structs for table init, header init, register write, packet init, DMA shared memory, and tag status; validation helpers (`ipa_cmd_*_valid`); command-pool helpers; builders like `ipa_cmd_table_init_add`, `ipa_cmd_hdr_init_local_add`, `ipa_cmd_register_write_add`, `ipa_cmd_dma_shared_mem_add`; pipeline clear sequence helpers.
- Dependencies/integration: Built on `gsi_trans` command transactions and `ipa_cmd_payload_alloc()` from the AP command endpoint’s DMA pool; depends on IPA memory layout (`ipa_mem_find`, `ipa->mem_offset`), register definitions (`ipa_reg`), and endpoint naming (`ipa->name_map`).
- Risks: Payload layouts are hardware ABI; version-specific opcode/flag encoding for v4.0+ and v5.0+ is subtle; offset/size validation is split across several helpers and must happen before issuing commands; pipeline-clear completion relies on a special command TX data transfer and `ipa->completion`.
- Study notes: This file shows how higher-level IPA operations are encoded into generic GSI TREs: one immediate command equals one TRE whose `len_opcode` field carries the IPA opcode instead of a byte count.
