# Research: sources/bpf-next/tools/usb/usbip/cleanup.sh

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/cleanup.sh`
**Purpose:** removes autotools-generated build artifacts. **Important symbols/configuration:** optional `make distclean`, then `rm -vRf` over a fixed `FILES` list. **Dependencies/integration:** assumes a standard in-tree autotools layout. **Risks/study notes:** blunt cleanup script; safe for generated files listed here, but it is not selective beyond that list.
