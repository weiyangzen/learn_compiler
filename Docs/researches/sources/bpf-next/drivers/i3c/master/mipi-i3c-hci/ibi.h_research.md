# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/ibi.h

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/ibi.h`
- Purpose: shared IBI status bit definitions plus a helper to resolve a dynamic address back to an attached I3C device.
- Important symbols: `IBI_ERROR`, `IBI_LAST_STATUS`, `IBI_CHUNKS`, `IBI_TARGET_ADDR`, `IBI_DATA_LENGTH`; `i3c_hci_addr_to_dev()`.
- Integration role: both DMA and PIO backends parse IBI status using these macros and use the helper to locate the target descriptor.
- Risks/study notes: lookup is linear over attached I3C devices, which is fine for small bus sizes but not indexed.
