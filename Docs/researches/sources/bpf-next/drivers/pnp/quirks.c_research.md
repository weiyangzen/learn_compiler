# Research: sources/bpf-next/drivers/pnp/quirks.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/quirks.c`
Purpose: post-parse fixup layer for broken or incomplete PnP firmware descriptions. Important symbols: device-specific fixup helpers for AWE32, CMI8330, SoundBlaster, AD1815/AZT, plus system-level overlap fixups for PCI BARs, AMD MMCONFIG, and Intel MCH ranges; `pnp_fixups[]` drives dispatch through `pnp_fixup_device()`. Dependencies/integration: mutates option/resource lists after protocol parsing but before normal device use. Risks/study notes: these fixups silently alter allocation semantics based on ID matching, so they are high leverage and should be read alongside the affected device IDs when debugging unexpected resource layouts.
