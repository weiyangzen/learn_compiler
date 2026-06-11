# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_devlink.h

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_devlink.h`
- Declares the HiNIC devlink API surface and the on-disk firmware image format used by flash update.
- Important symbols are firmware constants (`HINIC_MAGIC_NUM`, `MAX_FW_FRAGMENT_LEN`, update type/module enums), completeness bitmasks like `_IMAGE_COLD_SUB_MODULES_MUST_IN`, and structs `fw_section_info_st`, `fw_image_st`, and `host_image_st`.
- Integration role is both compile-time shared metadata for flash logic and an implicit firmware ABI contract.
- Risk is high if changed casually: section enums, masks, and struct layout must match the updater image format and device firmware parser.
