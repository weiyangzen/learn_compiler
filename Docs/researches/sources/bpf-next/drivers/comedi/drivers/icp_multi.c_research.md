# Research: sources/bpf-next/drivers/comedi/drivers/icp_multi.c

Source group: `group-001205-6c7c55629332`
Grouped report: `Docs/researches/groups/group-001205-6c7c55629332_research.md`

## `sources/bpf-next/drivers/comedi/drivers/icp_multi.c`
PCI Comedi driver for Inova ICP_MULTI boards, supporting polled AI/AO plus DI/DO over BAR2 MMIO. Important symbols are the ADC/DAC CSR bitfields, shared analog range table `icp_multi_ranges`, and the reset routine that disables interrupts and zeroes outputs. Integration is a standard four-subdevice PCI auto-attach; risks/study notes: counters and interrupt-driven acquisition are intentionally unimplemented, AI/AO depend on tight busy-poll semantics, current-vs-voltage input selection is jumper-defined and invisible to software, and output reset assumes 0..5V for zeroing.
