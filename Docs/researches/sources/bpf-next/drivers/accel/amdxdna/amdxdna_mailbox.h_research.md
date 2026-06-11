# Research: sources/bpf-next/drivers/accel/amdxdna/amdxdna_mailbox.h

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_mailbox.h`
- Purpose: public mailbox transport API and resource descriptors.
- Key symbols/config: `xdna_mailbox_msg`, `xdna_mailbox_res`, `xdna_mailbox_chann_res`, channel lifecycle/send prototypes.
- Dependencies/integration: consumed by AIE2 PCI code and mailbox helper/message layers.
- Risks/study notes: comments describe message splitting as supported, but the implementation shown sends a single package and rejects oversize payloads larger than ring size.
