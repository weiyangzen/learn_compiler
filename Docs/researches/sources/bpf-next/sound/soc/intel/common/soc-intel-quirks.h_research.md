# Research: sources/bpf-next/sound/soc/intel/common/soc-intel-quirks.h

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/intel/common/soc-intel-quirks.h`
Purpose: small shared quirk-detection header, mainly for Bay Trail CR vs non-CR platform detection.

Important symbols/configuration: inline `soc_intel_is_byt_cr(struct platform_device *pdev)`; conditional compilation under `IS_REACHABLE(CONFIG_IOSF_MBI)`; DMI override table `force_bytcr_table`.

Dependencies/integration: pulls in x86 SoC helpers, DMI, IOSF MBI access, and platform IRQ resource lookup. It is meant to be included by both SST and SOF-side Intel audio code.

Risks/study notes: detection stacks multiple heuristics: SoC family check, DMI force list, PMC BIOS_CONFIG bits, then IRQ-resource fallback. The last fallback intentionally treats some single-IRQ systems as CR even if hardware probing is inconclusive, so this is compatibility-biased logic rather than strict identification.
