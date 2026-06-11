# Research: sources/bpf-next/sound/soc/amd/acp/acp-sdw-mach-common.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-sdw-mach-common.c`
- Purpose: tiny common helper layer mapping SoundWire link IDs and backend IDs to ACP63/ACP70 CPU pin IDs.
- Important symbols: `get_acp63_cpu_pin_id()` and `get_acp70_cpu_pin_id()`, both exported in namespace `SND_SOC_AMD_SDW_MACH`.
- Dependencies/integration: called from both legacy and SOF SoundWire machine drivers when synthesizing BE link names and CPU DAI names.
- Risks: mappings are hard-coded and narrow; unsupported `sdw_link_id` or `be_id` immediately fail link creation.
- Study notes: `ACP63` has asymmetric SW0/SW1 pin numbering, while `ACP70` collapses both links onto a common audio pin scheme.
