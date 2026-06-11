# Research: sources/bpf-next/drivers/scsi/snic/vnic_stats.h

Source group: `group-003280-37178b026c63`
Grouped report: `Docs/researches/groups/group-003280-37178b026c63_research.md`

## `sources/bpf-next/drivers/scsi/snic/vnic_stats.h`
- Purpose: defines the shared statistics layout for vNIC transmit/receive counters.
- Important symbols: `struct vnic_tx_stats`, `struct vnic_rx_stats`, and `struct vnic_stats`; fields are 64-bit monotonically increasing counters, with reserved tail space in each block.
- Dependencies: standalone ABI/data header.
- Integration role: provides a memory layout for stats DMA/MMIO snapshots or firmware exchange shared by driver and hardware/firmware.
- Risks: reserved arrays imply fixed binary size and future expansion; any code copying these structs must preserve alignment and endianness assumptions from the producer.
- Study notes: this is generic Ethernet-oriented telemetry reused under the SCSI-over-vNIC driver.
