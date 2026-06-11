# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_debugfs.h

Source group: `group-002466-8243ecbb5601`
Grouped report: `Docs/researches/groups/group-002466-8243ecbb5601_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_debugfs.h`
- Purpose: supporting types/constants for the debugfs implementation.
- Important symbols: management-table bit masks (`HCLGE_DBG_MNG_*`), DFX BD-number offsets (`HCLGE_DBG_DFX_*_OFFSET`), helper structs such as `hclge_qos_pri_map_cmd`, `hclge_dbg_bitmap_cmd`, `hclge_dbg_reg_type_info`, `hclge_dbg_func`, `hclge_dbg_vlan_cfg`.
- Dependencies: includes `linux/etherdevice.h` and `hclge_cmd.h`; uses `enum hnae3_dbg_cmd`, `enum hclge_opcode_type`, `read_func`, and `struct hclge_dev` from included headers.
- Integration role: shared schema/header for `hclge_debugfs.c`, especially for typed interpretation of descriptor payloads and command dispatch records.
- Risks: bitfields in `hclge_qos_pri_map_cmd` and `hclge_dbg_bitmap_cmd` are compact but can be compiler-layout sensitive conceptually; in this code they are used against firmware payload bytes, so any portability change would matter.
- Study notes: this header is intentionally lightweight; most operational logic lives in `hclge_debugfs.c`.
