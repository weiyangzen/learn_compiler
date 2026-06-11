# Research: sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.2.c

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.2.c`
- Purpose: IPA v4.2 SoC description; notably simpler than later v4.x variants and exported as `ipa_data_v4_2`.
- Important symbols/configuration: Minimal source/destination group enums, one DDR QSB entry, eight endpoint definitions including modem command/LAN RX peers, and source TX sequencing that still uses `IPA_SEQ_1_PASS_SKIP_LAST_UC`.
- Dependencies/integration: Endpoint/channel table feeds GSI setup; memory table and power/interconnect table feed IPA setup and power voting; older-style hashed filter/route regions have `size = 0`, signaling different table capabilities.
- Risks: v4.2 needs special runtime handling elsewhere for modem channel allocation and flow control; zero-sized hashed regions and fixed offsets are easy to misuse if higher layers assume hashed tables exist; deprecated `imem_addr`/`imem_size` are still populated here.
- Study notes: This file is the clearest “transition” generation: v4 register model, but older feature set, no `backward_compat`, and much smaller memory/resource provisioning than v4.5+.
