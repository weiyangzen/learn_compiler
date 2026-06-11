# Research: sources/bpf-next/drivers/usb/typec/altmodes/Makefile

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/typec/altmodes/Makefile`
- Purpose: build rules for alternate mode drivers.
- Important mapping: `typec_displayport.o` from `displayport.o`, `typec_nvidia.o` from `nvidia.o`, `typec_thunderbolt.o` from `thunderbolt.o`.
- Dependencies: conditional on `CONFIG_TYPEC_*_ALTMODE`.
- Integration role: creates separate modules per alternate mode family.
- Risk/study note: the object naming shows the exported module names userspace will see.
