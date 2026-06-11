# Research: sources/bpf-next/drivers/reset/reset-mpfs.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-mpfs.c`
Purpose: PolarFire SoC peripheral reset controller with both platform and auxiliary registration paths.

Important symbols/configuration: Resets are bits in `REG_SUBBLK_RESET_CR`; DT IDs reuse clock IDs, offset by `CLK_ENVM`, and `mpfs_reset_xlate()` rejects `CLK_RESERVED` to avoid fabric reset. `mpfs_reset_controller_register()` lets another driver spawn this controller as an auxiliary child.

Dependencies/integration: One implementation serves MFD/platform probing and auxiliary-device probing; auxiliary path receives a `regmap *` via `platform_data`. Exported symbol lives in namespace `MCHP_CLK_MPFS`.

Risks/study notes: The reuse of clock IDs as reset IDs is a key ABI detail. `nr_resets` is only 30, so the custom xlate is essential to remap from sparse clock numbering into dense controller indices.
