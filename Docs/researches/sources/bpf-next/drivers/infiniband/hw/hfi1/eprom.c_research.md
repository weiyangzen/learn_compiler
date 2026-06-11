# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/eprom.c

Source group: `group-001980-4cecfae3f60f`
Grouped report: `Docs/researches/groups/group-001980-4cecfae3f60f_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/eprom.c`
- Purpose: EPROM access and parsing for platform configuration data stored on discrete HFI1 hardware.
- Important symbols/config: partition constants `P0_SIZE/P1_SIZE/P2_START`, page constants `EP_PAGE_SIZE`, EPROM commands (`CMD_READ_DATA`, `CMD_RELEASE_POWERDOWN_NOID`), resource timeout `EPROM_TIMEOUT`; parsers for two formats: simple partition magic (`IMAGE_START_MAGIC`) and segmented directory/footer format (`FOOTER_MAGIC`, `struct hfi1_eprom_footer`, `struct hfi1_eprom_table_entry`).
- Dependencies: chip-resource locking (`acquire_chip_resource()` / `CR_EPROM`), low-level CSR access (`ASIC_EEP_*`), PCI device ID gating (`PCI_DEVICE_ID_INTEL0`), and common kernel memory/string helpers.
- Integration role: initializes EPROM accessibility in `eprom_init()` and provides `eprom_read_platform_config()` for higher-level configuration loading.
- Risks: the code assumes only discrete chips have EPROM. The segmented parser is careful, but still trusts on-device metadata enough that malformed content can force many error branches. Pointer arithmetic on `void *` appears repeatedly, relying on kernel compiler extensions.
- Study notes: the format split is important: first probe segment footer magic at the end of segment 0, else fall back to the old fixed-partition scheme.
