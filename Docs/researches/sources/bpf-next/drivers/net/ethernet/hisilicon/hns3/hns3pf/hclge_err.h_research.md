# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_err.h

Source group: `group-002466-8243ecbb5601`
Grouped report: `Docs/researches/groups/group-002466-8243ecbb5601_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_err.h`
- Purpose: declarations and constants for the PF error-handling subsystem.
- Important symbols: register addresses/masks (`HCLGE_RAS_PF_OTHER_INT_STS_REG`, `HCLGE_*_INT_EN*`, `HCLGE_*_MASK`), BD-count minima, error/module/type enums, and metadata structs (`hclge_hw_blk`, `hclge_hw_error`, `hclge_sum_err_info`, `hclge_type_reg_err_info`, `hclge_mod_reg_common_msg`).
- Dependencies: `hclge_main.h`, `hclge_debugfs.h`, `hnae3.h`.
- Integration role: provides the hardware-facing constants and typed containers consumed by `hclge_err.c` for interrupt programming, firmware log parsing, and module register dumping.
- ABI/config sensitivity: several constants encode exact firmware command reply layouts and register-bit meanings; `HCLGE_REG_NUM_MAX`, BD counts, and descriptor sizing assumptions are foundational to safe parsing.
- Risks: stale masks or enum IDs would corrupt error interpretation or reset escalation decisions. The file also mixes NIC and RoCEE domains, so version/capability guards in callers matter.
- Study notes: treat this as the vocabulary file for `hclge_err.c`: bit masks define what is queried/enabled, enums define how parsed errors are labeled, and structs define the in-memory format of aggregate error records.
