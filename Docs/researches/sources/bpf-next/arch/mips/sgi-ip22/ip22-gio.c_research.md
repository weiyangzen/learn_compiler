# Research: sources/bpf-next/arch/mips/sgi-ip22/ip22-gio.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-gio.c`
- Purpose: implements the IP22 GIO bus as a Linux `bus_type`, probes slot contents, and registers discovered GIO devices.
- Key symbols: `gio_bus_type`, `gio_match_device()`, exported `gio_dev_get/put`, `gio_device_register/unregister`, `gio_register_driver/unregister_driver`, `gio_set_master()`, `ip22_check_gio()`, `ip22_gio_init()`.
- Dependencies/integration: uses DBE-safe probing (`get_dbe`) against GIO slots, manipulates `sgimc->giopar` for bus width/mastering, exposes sysfs attrs (`modalias`, `name`, `id`), and requests a GIO bus resource window.
- Risks/study notes: slot identification is heuristic for some devices (fake Newport/GR2 IDs, mystery-register probe). `sgimc->giopar` updates are direct and global, so ordering with other GIO setup matters.
