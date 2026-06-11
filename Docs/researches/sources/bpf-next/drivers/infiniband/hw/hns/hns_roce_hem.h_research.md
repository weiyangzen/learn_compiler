# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_hem.h

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_hem.h`
Purpose: public HEM/BA-table definitions and APIs.

Important symbols: HEM table type enum differentiates mapped context tables (`QPC`, `MTPT`, `CQC`, etc.) from unmapped tables (`MTT`, `CQE`, `SRQWQE`, etc.). `check_whether_bt_num_{1,2,3}` macros encode how many BA table levels each type/hop-count combination requires. `struct hns_roce_hem` and `struct hns_roce_hem_mhop` model allocated chunks and multi-hop geometry.

Dependencies: uses `HNS_ROCE_HOP_NUM_0` from `hns_roce_device.h`.

Integration role: contract for HEM table users and for the MTR/memory management layer.

Risks/study notes: the BT-level macros are compact but non-obvious; understanding them is essential before modifying `hns_roce_hem.c`.
