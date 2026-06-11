# Research: sources/bpf-next/arch/mips/sgi-ip22/ip22-platform.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-platform.c`
- Purpose: registers platform devices for on-board SCSI, Ethernet, audio, buttons, RTC, and serial on IP22 systems.
- Key symbols: `sgiwd93_*` devices/data, `sgiseeq_*` devices/data, `sgi_hal2_devinit()`, `sgi_button_devinit()`, `sgi_ds1286_devinit()`, `sgi_zilog_devinit()`.
- Dependencies/integration: pulls register pointers from `hpc3c0/hpc3c1`, reads MAC addresses from NVRAM/EEPROM, and emits a set of platform devices consumed by generic SGI drivers.
- Risks/study notes: error handling is per-device and mostly non-transactional. The second Ethernet path mutates `sgimc->giopar` and HPC3 registers directly to bring up the mezzanine NIC.
