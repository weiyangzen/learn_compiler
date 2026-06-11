# Research: sources/bpf-next/drivers/net/ethernet/apple/Makefile

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apple/Makefile`
- Purpose: build mapping for legacy Apple Ethernet drivers.
- Important symbols/config: `CONFIG_MACE`, `CONFIG_BMAC`, and `CONFIG_MACMACE` map directly to `mace.o`, `bmac.o`, and `macmace.o`.
- Dependencies/integration: straightforward Kbuild glue for the Apple subtree.
- Risks/study notes: no runtime behavior here; useful only for build surface identification.
