# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/fw.c

Source group: `group-002765-ef76bcabe055`
Grouped report: `Docs/researches/groups/group-002765-ef76bcabe055_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/fw.c`
- Purpose: parses and validates firmware images, extracts descriptor data, verifies checksums, and projects firmware capabilities into driver/mac80211 configuration.
- Descriptor walking centers on `carl9170_fw_find_desc()`, `carl9170_fw_verify_descs()`, and `carl9170_find_fw_desc()`. The logic treats the firmware as a descriptor-bearing blob starting at the `OTUS_MAGIC` descriptor and ending at `LAST_MAGIC`.
- `carl9170_fw_checksum()` validates both firmware payload CRC and descriptor-header CRC when a `CHK` descriptor is present. `valid_dma_addr()` and `valid_cpu_addr()` fence firmware-supplied addresses against SRAM/PRAM ranges from `hw.h`.
- `carl9170_fw()` is the main capability loader. It checks mandatory features (`COMMAND_PHY`, `HANDLE_BACK_REQ`, `USB_INIT_FIRMWARE`), sets booleans like `tx_stream`, `rx_stream`, `rx_filter`, `hw_counters`, `ba_filter`, `disable_offload_fw`, and publishes interface combinations and `wiphy` flags/modes.
- Integration role: `carl9170_parse_firmware()` is a pre-registration step used before `main.c` allocates runtime structures sized by firmware data, such as `fw.vif_num`, `fw.mem_blocks`, TX headroom, and supported interface types.
- Risks: firmware descriptors are trusted only after shape/range checks, but many later driver allocations and limits derive from them. A malformed but checksum-valid image could still stress assumptions; the code explicitly treats implausible values as “malicious tampering.”
