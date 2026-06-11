# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hwif.h

Source group: `group-002471-765f9ab20320`
Grouped report: `Docs/researches/groups/group-002471-765f9ab20320_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_hwif.h`
Declares the hardware-interface types, function attributes, PF/VF helpers, and BAR/doorbell/MSI-X control APIs. Key symbols are `struct hinic3_func_attr`, `struct hinic3_hwif`, PF-status and doorbell enums, and macros like `HINIC3_IS_PF/HINIC3_IS_VF`. It provides the typed interface consumed by hwdev, EQ, cmdq, and NIC code. Study note: the `static_assert(sizeof(struct hinic3_func_attr) == 20)` shows layout sensitivity.
