# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/Makefile

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/Makefile`
- Purpose: object list for the ENIC driver.
- Important symbols/config: builds monolithic `enic.o` from `enic_main.o`, queue/intr/resource/vNIC helpers, ethtool/classifier code, and RX/TX specializations.
- Integration role: shows architectural split: main PCI/netdev logic plus `vnic_*` abstractions and ENIC-specific queue/resource glue.
- Risks/study notes: several referenced objects are outside this prompt, so visible files are only part of the runtime behavior.
