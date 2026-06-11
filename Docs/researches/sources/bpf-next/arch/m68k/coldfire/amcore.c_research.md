# Research: sources/bpf-next/arch/m68k/coldfire/amcore.c

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/coldfire/amcore.c`
Board file for Sysam AMCORE: registers a DM9000 NIC, physmap NOR flash partitions, an RTC platform device, and I2C board info for a `ds1338`. Key symbols are the `dm9000_resources`, `flash_device`, `amcore_i2c_info`, and `init_amcore()` with `arch_initcall`; it depends on platform-device registration, MTD physmap, I2C board registration, and `mcf_autovector()` for NIC IRQ prep. Integration is board-specific device population on top of generic ColdFire core support; risks are fixed physical addresses/IRQ numbers and direct pre-init interrupt policy outside any discoverable DT/pinctrl model.
