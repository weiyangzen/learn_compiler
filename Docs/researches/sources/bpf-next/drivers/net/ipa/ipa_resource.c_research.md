# Research: sources/bpf-next/drivers/net/ipa/ipa_resource.c

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_resource.c`
- Programs IPA source/destination resource-group limits from SoC configuration data.
- Important symbols: `ipa_resource_limits_valid()` checks supported group counts and rejects nonzero limits for unsupported groups; `ipa_resource_config_src()` and `_dst()` split limit programming across `{01,23,45,67}` register banks; `ipa_resource_config_common()` encodes min/max pairs into MMIO.
- Study notes: there is no deconfig path because resource partitioning is treated as one-way hardware initialization; build-time assumption caps resource groups at 8.
