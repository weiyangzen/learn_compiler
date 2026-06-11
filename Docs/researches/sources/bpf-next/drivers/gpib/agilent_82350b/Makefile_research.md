# Research: sources/bpf-next/drivers/gpib/agilent_82350b/Makefile

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gpib/agilent_82350b/Makefile`
Purpose: build file for the Agilent 82350B family PCI(e) GPIB driver.

Important symbols/configuration: `obj-$(CONFIG_GPIB_AGILENT_82350B) += agilent_82350b.o`.

Dependencies/integration: builds a single module containing the board driver and its multiple registered `gpib_interface` variants.

Risks/study notes: trivial kbuild glue.
