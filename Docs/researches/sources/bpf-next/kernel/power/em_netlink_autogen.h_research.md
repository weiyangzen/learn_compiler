# Research: sources/bpf-next/kernel/power/em_netlink_autogen.h

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/power/em_netlink_autogen.h`
- Purpose: generated declarations for the energy-model generic-netlink family.
- Important symbols: handler prototypes, `DEV_ENERGYMODEL_NLGRP_EVENT`, and extern `dev_energymodel_nl_family`.
- Dependencies: includes netlink/genetlink headers plus the UAPI family definitions.
- Integration role: shared contract between generated family registration and handwritten netlink implementation.
- Study notes: like the `.c` peer, this should be treated as generated ABI glue rather than handwritten kernel logic.
