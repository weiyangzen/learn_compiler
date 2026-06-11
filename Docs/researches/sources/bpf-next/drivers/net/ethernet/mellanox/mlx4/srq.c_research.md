# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/srq.c

Source group: `group-002553-d8f0150e1c13`
Grouped report: `Docs/researches/groups/group-002553-d8f0150e1c13_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/srq.c`
- Purpose: SRQ object lifecycle for `mlx4`, including hardware command wrappers, ICM backing allocation, table lookup, async event dispatch, and SR-IOV-aware allocation/free paths.
- Important symbols/configuration: `mlx4_srq_event()` looks up the SRQ in `srq_table->tree`, safely takes a refcount, invokes the SRQ callback, and completes teardown when the last reference drops. `__mlx4_srq_alloc_icm()` / `__mlx4_srq_free_icm()` manage bitmap entries plus SRQ and CMPT tables. `mlx4_srq_alloc()` builds an `mlx4_srq_context` mailbox and issues `SW2HW_SRQ`; `mlx4_srq_free()` issues `HW2SW_SRQ`, removes the radix entry, waits for in-flight refs, then frees ICM.
- Dependencies: depends on `mlx4_cmd*`, `mlx4_bitmap_*`, `mlx4_table_get/put`, radix tree APIs, and multi-function wrappers (`MLX4_CMD_ALLOC_RES` / `MLX4_CMD_FREE_RES`) when `mlx4_is_mfunc(dev)` is true.
- Integration role: the shared receive queue backend used by upper layers; coordinates software tracking with firmware object creation and destruction.
- Risks: teardown correctness depends on the SRQ refcount protocol between async events and `mlx4_srq_free()`. In multi-function mode, allocation/free are delegated through the resource tracker, so failures can come from both quota policy and low-level ICM setup.
- Study notes: separate “resource number + table backing” from “firmware ownership state”. The SW2HW/HW2SW commands are the ownership transition; bitmap/table allocation alone is not enough.
