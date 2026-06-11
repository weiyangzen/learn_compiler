# Research: sources/bpf-next/drivers/mtd/nand/core.c

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/nand/core.c`
- Purpose: generic NAND device framework: erased-buffer checks, BBT-backed bad-block policy, generic erase helpers, ECC engine selection/init, and base `nand_device` initialization.
- Important symbols/config: `nand_check_erased_ecc_chunk()` is the erased-page heuristic that checks data, ECC, and optional OOB, then normalizes corrected erased content back to `0xFF`. `nanddev_isbad()` lazily populates the BBT via `ops->isbad()`. `nanddev_markbad()` updates low-level markers and the in-memory BBT. `nanddev_ecc_engine_init()` chooses none/software/on-die/on-host ECC via user/default config and `nand_ecc_init_ctx()`. `nanddev_init()` seeds `mtd_info` geometry from `nand_memory_organization`.
- Dependencies/integration: bridges `struct nand_device` ops with generic MTD fields and with the ECC-engine abstraction in `ecc.c`. Uses BBT helpers from `bbt.c`.
- Risks: BBT persistence is not implemented in this layer, so worn/reserved state is only cached in memory unless the chip/controller’s own bad-block marking is authoritative. `nanddev_isbad()` bypasses checks entirely when `mtd_check_expert_analysis_mode()` is active.
- Study notes: this is the central policy file for generic NAND. Most controller drivers supply low-level ops and requirements; this layer turns them into common MTD behavior.
