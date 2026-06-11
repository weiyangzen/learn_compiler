# Research: sources/bpf-next/drivers/mtd/nand/raw/cadence-nand-controller.c

Source group: `group-002337-7db5e85b7de6`
Grouped report: `Docs/researches/groups/group-002337-7db5e85b7de6_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/cadence-nand-controller.c`
- Purpose: full platform driver for Cadence HPNFC NAND controllers. It mixes three hardware modes described in the header comment: `CDMA` for page/block operations, generic command mode for arbitrary NAND op sequences, and SDMA/PIO-style paths for generic data phases.
- Important symbols/config:
  - Large register/mask block defines controller, BCH, PHY, timing, generic-command, and CDMA descriptor ABI.
  - Core state lives in `struct cdns_nand_ctrl`; per-chip state in `struct cdns_nand_chip`; on-wire DMA descriptor in `struct cadence_nand_cdma_desc`.
  - NAND controller hooks are `cadence_nand_controller_ops` with `attach_chip`, `exec_op`, and `setup_interface`.
  - ECC capability discovery is runtime-driven via `cadence_nand_read_bch_caps()`, `nand_ecc_choose_conf()`, and per-chip `corr_str_idx`.
- Dependencies/integration:
  - Uses Linux raw NAND core, MTD, OF/platform probing, DMA mapping, optional DMAEngine memcpy for slave DMA, IRQ/completion synchronization, and NAND op parser patterns.
  - Integrates page I/O through `chip->ecc.*` callbacks, generic command execution through `nand_op_parser_exec_op()`, and DT child nodes as separate chips/CS assignments.
  - Timing setup is split across SDR and NVDDR helpers, with board tuning from `cdns,board-delay-ps` and match data such as `if_skew` / `has_dma`.
- Risks:
  - `cadence_nand_init()` dereferences `cdns_ctrl->dmac->device` even when `has_dma` is false, which looks like a null-deref path.
  - IRQ wait paths are inconsistent about `reinit_completion()`, so stale completions are a study point for missed/early wakeups.
  - `cadence_nand_set_timings()` does not restore every NVDDR-related register cached in `struct cadence_nand_timings`; multi-chip retiming may be incomplete.
  - Data layout code for raw/OOB paths is intricate and BBM/OOB/ECC interleaving sensitive.
- Study notes: follow the flow `probe -> cadence_nand_init -> cadence_nand_chips_init -> nand_scan -> attach_chip`; then trace I/O paths `read_page/write_page`, `read_page_raw/write_page_raw`, and generic `exec_op` dispatch. The ECC/OOB policy is tightly coupled to controller metadata size and skip-bytes registers.
