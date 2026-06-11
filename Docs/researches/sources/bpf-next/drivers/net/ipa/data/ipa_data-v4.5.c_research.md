# Research: sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.5.c

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/data/ipa_data-v4.5.c`
- Purpose: IPA v4.5 configuration snapshot, exporting `ipa_data_v4_5` and a richer resource/memory map than v4.2.
- Important symbols/configuration: Two QSB masters (DDR + PCIe), source/destination group enums with several `UNUSED_*` slots plus `UC_RX_Q`/`UC`, endpoint set including `MODEM_DL_NLO_TX`, large modem proc context/NAT/stats/event-ring memory layout, and `core_clock_rate = 150 MHz`.
- Dependencies/integration: The resource groups referenced in endpoint configs must match the resource tables; `ipa_mem_local_data[]` is later consumed to lay out IPA-local tables, headers, stats, and UC event ring regions.
- Risks: Comments flag uncertainty around clocking and interconnect semantics (`150? 60?`, `unused?` average bandwidth), so these values are likely derived from incomplete vendor sources; unused resource groups still consume indexed slots and must not be renumbered casually.
- Study notes: This is the first provided file with the “larger v4” memory layout that later v4.9 mostly keeps; compare it to v4.7 for a trimmed resource model using the same rough memory footprint.
