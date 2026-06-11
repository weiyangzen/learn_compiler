# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_iro_hsi.h

Source group: `group-002617-572ffa775b39`
Grouped report: `Docs/researches/groups/group-002617-572ffa775b39_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_iro_hsi.h`
- Purpose: generated-style offset accessors for firmware/storm internal RAM objects (“IRO” layout), turning indexed offset metadata into typed register/RAM address macros.
- Important symbols: the enum of IRO entries and the large set of `*_OFFSET(...)` / `*_SIZE` macros for T/M/U/X/Y/P storm stats, queue producers, overlay buffer addresses, RDMA assert levels, LL2 stats, and protocol-specific structures.
- Configuration/constants: `E4_IRO_ARR_OFFSET` selects the per-chip starting point inside the backing IRO array.
- Dependencies: assumes a visible `IRO` table/array of descriptors with `base`, `size`, `m1`, `m2` fields; those values are installed from `qed_init_ops.c` via `iro_arr`.
- Integration role: shared ABI layer between driver C code and firmware memory layout. Files like `qed_iscsi.c` use these macros to compute BAR0 RAM offsets safely.
- Risks: this header is pure macro arithmetic, so any mismatch between enum order and `iro_arr` contents is catastrophic but silent; there is at least one apparent typo-like macro name (`MSTORM_QUEUE_STAT_SIZ`) that consumers must use carefully.
- Study notes: do not read it as logic; read it as address-generation metadata. Cross-reference enum positions with `iro_arr` population in `qed_init_ops.c`.
