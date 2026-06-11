# Research: sources/bpf-next/arch/mips/loongson2ef/common/Makefile

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/Makefile`
Purpose: build list for common Loongson2EF support.

Important symbols/configuration: core objects include setup/init/env/time/reset/irq/bonito-irq/mem/machtype/platform, optional `pci.o`, serial support, RTC, CS5536 subdir, and suspend support.

Dependencies/integration: determines which common services are available based on config flags like `CONFIG_PCI`, `CONFIG_CS5536`, `CONFIG_SUSPEND`.

Risks: none directly.

Study notes: useful for identifying which functionality likely lives outside this prompt subset.
