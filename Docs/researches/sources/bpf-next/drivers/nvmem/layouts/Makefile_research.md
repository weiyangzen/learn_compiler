# Research: sources/bpf-next/drivers/nvmem/layouts/Makefile

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/layouts/Makefile`
Purpose: builds the enabled layout parser objects.

Important symbols/configuration: each `obj-$(CONFIG_NVMEM_LAYOUT_...)` maps to one parser object: `sl28vpd.o`, `onie-tlv.o`, and `u-boot-env.o`.

Dependencies/integration: subordinate to the top-level NVMEM Makefile.

Risks/study notes: small but useful for module naming and dependency tracing.
