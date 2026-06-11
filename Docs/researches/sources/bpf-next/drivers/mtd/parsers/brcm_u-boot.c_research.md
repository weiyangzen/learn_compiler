# Research: sources/bpf-next/drivers/mtd/parsers/brcm_u-boot.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/brcm_u-boot.c`
Purpose: lightweight Broadcom U-Boot environment parser that finds up to two `uEnv` headers within the first 2 MiB. Key symbols: `BRCM_U_BOOT_MAX_OFFSET`, `BRCM_U_BOOT_STEP`, `BRCM_U_BOOT_MAGIC`, `brcm_u_boot_header`, and name table `{"u-boot-env","u-boot-env-backup"}`. Dependencies/integration: linear `mtd_read()` probing, OF compatible `"brcm,u-boot"`, registers as parser `"brcm_u-boot"`. Risks/study notes: no bounds validation on `header.length`, no cleanup hook because names are static, and discovery is purely header-based with 4 KiB stride assumptions.
