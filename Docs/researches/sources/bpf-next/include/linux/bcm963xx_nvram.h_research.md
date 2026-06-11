# Research: sources/bpf-next/include/linux/bcm963xx_nvram.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcm963xx_nvram.h`
- Purpose: definition and validation helper for Broadcom BCM963xx board NVRAM format.
- Important symbols: size constants `BCM963XX_NVRAM_V4_SIZE`/`V5_SIZE`, NAND partition enum, `struct bcm963xx_nvram`, accessors `bcm963xx_nvram_nand_part_offset/size`, and inline checksum verifier `bcm963xx_nvram_checksum()`.
- Dependencies: CRC32, Ethernet address constants, size helpers.
- Integration role: boot/platform code can parse board identity, MAC base/count, PSI size, and NAND partition layout from flash NVRAM.
- Risks: the header explicitly warns not to use `sizeof(struct bcm963xx_nvram)` as a minimum required layout because the struct is versioned and may grow. Checksum calculation depends on version-specific length and zeroing the checksum field position.
- Study notes: partition offsets/sizes are expressed in KiB units and converted to bytes by helpers; version `<=4` selects the shorter checksum domain.
