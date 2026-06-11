# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/coredump.h

Source group: `group-002721-8c67a5e6d94e`
Grouped report: `Docs/researches/groups/group-002721-8c67a5e6d94e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/coredump.h`
- Purpose: coredump public interface and on-disk dump format definitions.
- Important symbols/config:
  - `enum ath10k_fw_crash_dump_type` defines TLV payload classes.
  - `struct ath10k_dump_file_data`, `struct ath10k_tlv_dump_data`, and `struct ath10k_dump_ram_data_hdr` define the dump file binary layout.
  - `enum ath10k_mem_region_type`, `struct ath10k_mem_section`, `struct ath10k_mem_region`, and `struct ath10k_hw_mem_layout` model hardware dumpable memory.
- Dependencies/integration:
  - Includes `core.h` and exposes create/register/submit/destroy APIs, with `CONFIG_DEV_COREDUMP` stubs when disabled.
  - Shares global `ath10k_coredump_mask` with `core.c`.
- ABI/binary relevance:
  - The comment explicitly marks `enum ath10k_mem_region_type` as part of userspace ABI.
  - Packed structs mean field order/size are significant; endian annotations show serialization contract.
- Risks:
  - Any format drift in packed structs or enum values breaks dump consumers.
  - Stubbed-out inline implementations hide feature absence cleanly, so callers may not notice dump support is disabled.
- Study notes:
  - This header is the stable reference for parsing ath10k crash dumps; pair it with `coredump.c` for actual population rules.
