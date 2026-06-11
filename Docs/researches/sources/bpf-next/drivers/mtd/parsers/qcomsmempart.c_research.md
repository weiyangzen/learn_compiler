# Research: sources/bpf-next/drivers/mtd/parsers/qcomsmempart.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/qcomsmempart.c`
Purpose: Qualcomm parser that imports partition layout from SMEM shared-memory flash tables. Important symbols: SMEM ids/magics, packed `smem_flash_pentry` and `smem_flash_ptable`, `parse_qcomsmem_part()`, and cleanup hook freeing duplicated names. Dependencies/integration: uses `qcom_smem_get()`, version-specific table sizing for v3/v4, parser name `"qcomsmem"`, OF compatible `"qcom,smem-part"`. Risks/study notes: explicitly rejects NOR devices when `CONFIG_MTD_SPI_NOR_USE_4K_SECTORS` is enabled because offsets are eraseblock-based, `attr` is copied directly into `mask_flags`, and only non-empty entry names become partitions.
