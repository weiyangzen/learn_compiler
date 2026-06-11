# Research: sources/bpf-next/drivers/ata/sata_promise.h

Source group: `group-001050-72b93dd8976f`
Grouped report: `Docs/researches/groups/group-001050-72b93dd8976f_research.md`

## `sources/bpf-next/drivers/ata/sata_promise.h`
- Purpose: shared Promise packet-format helpers used by `sata_promise.c` to assemble controller command packets for DMA/nodata ATA requests.
- Important symbols/configuration: `enum pdc_packet_bits` defines packet header/control bit meanings such as `PDC_PKT_READ`, `PDC_PKT_NODATA`, `PDC_PKT_CLEAR_BSY`, `PDC_PKT_WAIT_DRDY`, and `PDC_LAST_REG`. Inline builders `pdc_pkt_header()`, `pdc_pkt_footer()`, `pdc_prep_lba28()`, and `pdc_prep_lba48()` encode taskfile registers into the packet byte stream.
- Dependencies: depends only on `<linux/ata.h>` types/macros (`ata_taskfile`, `ATA_REG_*`, `ATA_DEVICE_OBS`, `ATA_DEV1`, taskfile flag bits). It is tightly coupled to the packet layout expected by Promise hardware and to the caller allocating/filling the buffer correctly.
- Integration role: `sata_promise.c` uses these helpers in `pdc_qc_prep()` to compose command packets around DMA SG pointers and final command/footer bytes, instead of open-coding all ATA register packing.
- Risks/study notes: all helpers write raw bytes into a controller-owned packet buffer with no bounds checking; correctness depends on the caller using the exact expected buffer size and protocol. The functions assume only DMA or no-data ATA taskfiles in the header path, and use `BUG()` on unexpected protocols, so misuse is fatal rather than recoverable.
