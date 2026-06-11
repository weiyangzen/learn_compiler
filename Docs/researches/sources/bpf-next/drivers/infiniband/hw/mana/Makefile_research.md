# Research: sources/bpf-next/drivers/infiniband/hw/mana/Makefile

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/Makefile`
- Purpose: defines the MANA RDMA object composition.
- Key symbols/deps: builds `mana_ib.o` from `device.o main.o wq.o qp.o cq.o mr.o ah.o wr.o counters.o`.
- Risks/study notes: file list matches the code split: device/registration, low-level GDMA helpers, queue-pair lifecycle, CQ/WQ/WR handling, AH, MR/DM, and stats.
