# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_dcb.h

Source group: `group-002466-8243ecbb5601`
Grouped report: `Docs/researches/groups/group-002466-8243ecbb5601_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_dcb.h`
- Purpose: tiny feature gate for DCB support.
- Important symbols: `hclge_dcb_ops_set()` is declared only when `CONFIG_HNS3_DCB` is enabled; otherwise a no-op inline stub preserves call sites.
- Dependencies: includes `hclge_main.h` for `struct hclge_dev`.
- Integration role: lets the broader driver call DCB setup unconditionally while keeping builds valid when DCB is disabled.
- Risks: minimal; behavior difference is compile-time only.
- Study notes: this file exists to isolate `CONFIG_HNS3_DCB` from the rest of the PF code.
