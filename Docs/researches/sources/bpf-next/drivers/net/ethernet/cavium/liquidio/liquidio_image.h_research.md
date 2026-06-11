# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/liquidio_image.h

Source group: `group-002425-84b103087881`
Grouped report: `Docs/researches/groups/group-002425-84b103087881_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/liquidio_image.h`
- Purpose: firmware image file format definition plus filename/path constants.
- Important symbols: `LIO_FW_DIR`, `LIO_FW_BASE_NAME`, `LIO_FW_NAME_TYPE_*`, `LIO_NIC_MAGIC`, `struct octeon_firmware_desc`, `struct octeon_firmware_file_header`.
- Configuration/protocol: firmware file contains a magic, version string, boot command buffer, image count, per-image `(addr,len,crc32)` descriptors, and a header CRC; comments state numeric fields are in network byte order.
- Dependencies: used by `octeon_console.c` during validation and download.
- Integration role: this is the binary-tooling ABI for packaging firmware blobs that the driver can stage into Octeon memory and boot.
- Risks: fixed-length boot command and version fields constrain compatibility; header/image CRCs and byte order must match exactly or firmware load will fail.
- Study notes: read this together with `octeon_download_firmware()` to see which fields are enforced versus merely stored.
