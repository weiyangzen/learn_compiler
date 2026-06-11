# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_wqe.h

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_wqe.h`
- Purpose: defines hardware work-queue element segment layouts and helper setters shared by QP/SRQ code.
- Important symbols: flag bits `MTHCA_NEXT_*`, MLX flags, `MTHCA_INVAL_LKEY`, max doorbell batch constants, segment structs (`mthca_next_seg`, UD segs, bind/raddr/atomic/data/mlx segs), and inline helpers `mthca_set_data_seg()` / `_inval()`.
- Dependencies: Linux integer types plus `struct ib_sge` from included users.
- Integration role: binary-layout contract for send/recv WQE construction against HCA firmware/hardware.
- Risks: field packing and bit positions are ABI-critical; mistakes propagate directly into DMA-consumed descriptors.
- Study notes: the invalid sentinel LKey `0x100` is used repeatedly to pre-poison unused SG entries in QP/SRQ buffers.
