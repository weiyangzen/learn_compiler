# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_common.h

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_common.h`
- Declares common HiNIC helper macros and the wire-format `struct hinic_sge`.
- Important symbols are `UPPER_8_BITS`, `LOWER_8_BITS`, `struct hinic_sge`, and the endian/DMA helper prototypes.
- Integration role is shared low-level ABI support across the HiNIC driver.
- Risk is small; `struct hinic_sge` layout is hardware-facing and must remain stable.
