# Research: sources/bpf-next/include/linux/dsa/brcm.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dsa/brcm.h`
Tiny Broadcom DSA tag helper header with macros to pack/unpack port and queue identifiers into the tag field. Integration role is a shared encoding contract between the Broadcom sysport driver and the BRCM tagger. Risk/study note: this is pure bit packing with no bounds checks.
