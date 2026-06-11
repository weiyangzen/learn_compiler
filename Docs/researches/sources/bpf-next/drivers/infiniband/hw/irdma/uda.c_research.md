# Research: sources/bpf-next/drivers/infiniband/hw/irdma/uda.c

Source group: `group-001993-8f6667264717`
Grouped report: `Docs/researches/groups/group-001993-8f6667264717_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/uda.c`
- Purpose: implements UDA control-plane operations for address handles and multicast group programming through CQP WQEs, plus in-memory multicast membership bookkeeping.
- Important symbols:
  - AH path: `irdma_sc_access_ah`.
  - Multicast WQE path: `irdma_create_mg_ctx`, `irdma_access_mcast_grp`.
  - Software membership management: `irdma_sc_add_mcast_grp`, `irdma_sc_del_mcast_grp`, `irdma_compare_mgs`.
- Dependencies:
  - Uses `uda.h`/`uda_d.h` bitfield definitions, `type.h` control structures, and kernel Ethernet helpers.
  - Relies on `irdma_sc_cqp_get_next_send_wqe` and `irdma_sc_cqp_post_sq` from the CQP layer.
- Integration role:
  - Converts high-level AH or multicast state into hardware CQP WQEs.
  - Maintains packed multicast group context memory that hardware consumes.
- Risks:
  - AH and multicast WQEs are manually packed bit-by-bit; field mismatches are hard to detect.
  - Multicast deletion compacts the context array by moving the last valid entry into the removed slot; callers cannot rely on stable ordering.
  - `mg_id` bounds are checked, but other semantic validation is minimal in this visible code.
- Study notes:
  - The AH path is a good example of the driver’s CQP programming style: fill payload first, `dma_wmb`, then set header/valid bit.
  - The multicast software bookkeeping is separate from the hardware WQE emission path.
