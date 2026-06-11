# Research: sources/bpf-next/net/nfc/nci/spi.c

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/nfc/nci/spi.c`
Purpose: NCI-over-SPI transport glue for NFC controllers, handling frame headering, optional CRC, and ACK/NACK handshakes. Important symbols: `nci_spi_send()`, `nci_spi_read()`, `nci_spi_allocate_spi()`, `__nci_spi_send()`, `send_acknowledge()`, constants like `NCI_SPI_DIRECT_{READ,WRITE}`, `NCI_SPI_ACK_SHIFT`, `CRC_INIT`; `acknowledge_mode` switches between bare framing and CRC+ACK mode. Dependencies/integration: uses Linux SPI (`spi_sync`, `spi_message`), skb helpers, `crc_ccitt()`, and `struct nci_spi`/`struct nci_dev` from the NFC core; exported symbols make this a reusable lower layer for chip-specific NCI SPI drivers. Risks/study notes: send path frees the caller-owned skb unconditionally; ACK wait is completion-based with timeout/error collapse to `-EIO`; CRC mode prepends header bytes back onto RX skb before validation, so header/payload layout is subtle and worth tracing carefully.
