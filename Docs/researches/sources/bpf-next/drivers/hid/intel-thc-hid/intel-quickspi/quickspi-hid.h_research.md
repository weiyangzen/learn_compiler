# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-hid.h

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-hid.h`
Purpose: public HID shim prototypes for QuickSPI. Important symbols: probe/remove/send-report declarations.

Dependencies/integration: minimal header used by QuickSPI PCI and protocol layers. Risks/study notes: no policy here; all behavior is in the `.c` file and underlying protocol code.
