# Research: sources/bpf-next/drivers/ata/pata_amd.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_amd.c`
- Purpose/integration: Shared AMD/NVIDIA PCI PATA driver using libata BMDMA paths, with chipset-specific port op tables for AMD33/66/100/133 and NVIDIA variants.
- Key symbols/config: `timing_setup()` is the central timing encoder for both vendors; `nv_mode_filter()` combines cached BIOS UDMA bits from `host->private_data` with ACPI GTM limits; `amd_fifo_setup()` disables write posting for ATAPI and certain broken chips; init picks one of 10 `ata_port_info` profiles from PCI IDs and revision quirks.
- Risks/study notes: NVIDIA cable detection is explicitly distrusted, so transfer limits depend on saved firmware state and ACPI; AMD FIFO/simplex clearing differs by vendor/device; resume must restore FIFO/simplex state but does not recompute cached NVIDIA UDMA bits.
