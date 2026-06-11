# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-reddo.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-reddo.c`
Purpose: NECX keymap for the Reddo remote, documented as derived from `rc-msi-digivox-iii` but with a different `0x61d601` meaning and fewer buttons. Important symbols are the small `reddo[]` table and `RC_MAP_REDDO`. Integration role is to let an MSI-family receiver reuse near-identical decode logic while swapping map semantics. Risk: the file itself documents divergence from a sibling remote, which is useful study context when debugging map selection issues.
