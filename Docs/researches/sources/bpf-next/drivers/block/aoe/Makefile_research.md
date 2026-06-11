# Research: sources/bpf-next/drivers/block/aoe/Makefile

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/block/aoe/Makefile`
Purpose: build manifest for the AoE driver.

Important symbols/configuration: `obj-$(CONFIG_ATA_OVER_ETH) += aoe.o`; composite `aoe-y := aoeblk.o aoechr.o aoecmd.o aoedev.o aoemain.o aoenet.o`.

Dependencies/integration: ties the AoE subcomponents into one module/object when `ATA_OVER_ETH` is enabled.

Risks: component omission/order would break module init/exit or symbol availability.

Study notes: the split matches clear roles: block frontend, char control plane, command engine, device registry, module entry, and Ethernet transport.
