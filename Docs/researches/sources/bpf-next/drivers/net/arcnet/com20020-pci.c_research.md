# Research: sources/bpf-next/drivers/net/arcnet/com20020-pci.c

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/net/arcnet/com20020-pci.c`
- **Purpose:** PCI bus driver for COM20020-based ARCNET cards, including several vendor/card variants with per-card channel maps, LEDs, rotary IDs, and one- or two-port layouts.
- **Important symbols/configuration:** `com20020pci_probe/remove`; card metadata structs `com20020_pci_card_info`; LED helpers `led_tx_set`, `led_recon_set`; sysfs `backplane_mode`; large `pci_device_id` table mapping to different card-info profiles.
- **Dependencies:** PCI core, I/O BAR resource management, LED classdev, ARCNET core, shared COM20020 helpers and private structs from `com20020.h`.
- **Integration role:** Enumerates one or more ARCNET netdevices per PCI function, configures per-channel BAR offsets and card flags, registers LEDs/sysfs state, and uses `com20020_found()` for core registration.
- **Risks:** Multi-device cleanup is list-based and partially devm-managed; probe failures rely on `com20020pci_remove()` for rollback. Device naming can be altered by rotary switch logic. Hardware behavior varies significantly by `card_info_*` entry.
- **Study notes:** This file is best understood as a declarative hardware matrix plus a generic per-channel bring-up loop; most chipset behavior is delegated to shared COM20020 code not shown here.
