# Research: sources/bpf-next/drivers/ata/Makefile

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/ata/Makefile`
- **Purpose:** Kbuild object map for libata core and controller-specific drivers.
- **Important symbols/config:** `obj-$(CONFIG_SATA_ACARD_AHCI) += acard-ahci.o libahci.o`; `libata-y` composition and feature-conditioned additions.
- **Dependencies:** Kconfig symbols from `drivers/ata/Kconfig`.
- **Integration role:** Connects config selections to actual objects and shows that `acard-ahci` is layered on top of shared AHCI/libata objects rather than standalone.
- **Risks:** Ordering comments matter for some legacy drivers; shared-object linkage means behavior changes in `libahci`/`libata` can affect `acard-ahci` indirectly.
- **Study notes:** This file is the quickest way to see that `acard-ahci` depends on common AHCI infrastructure.
