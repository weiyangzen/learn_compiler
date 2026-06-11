# Research: sources/bpf-next/drivers/ata/pata_via.c

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/pata_via.c`
- Purpose: feature-rich VIA PATA driver that identifies southbridge generation via ISA bridge revision and applies many family quirks.
- Key symbols/config: `via_isa_bridges[]` is the core chipset table carrying human name, revision range, `udma_mask`, and quirk flags (`VIA_BAD_PREQ`, `VIA_BAD_AST`, `VIA_SATA_PATA`, etc.); `via_do_set_mode()` computes timings with libata’s `ata_timing_compute()` and programs setup/8-bit/drive/UDMA registers; `via_mode_filter()` blacklists a Transcend SSD on 82C586 and disables ATAPI DMA on known-bad systems; `via_tf_load()` preserves device register across ctl/IEN updates using `struct via_port.cached_device`.
- Dependencies/integration: libata BMDMA driver with optional 32-bit data xfer path (`via_port_ops_noirq`), DMI-based cable and ATAPI quirks, and controller fixups for FIFO/66 MHz clock state during probe and resume.
- Risks/study notes: controller identity comes from a separate bridge, not the IDE function; some chips lack enable bits or use SATA/PATA combo semantics; bad address-setup timing handling is encoded as a quirk flag, so timing bugs likely surfaced historically.
