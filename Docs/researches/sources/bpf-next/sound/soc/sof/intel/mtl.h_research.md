# Research: sources/bpf-next/sound/soc/sof/intel/mtl.h

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/mtl.h`
- Purpose/Integration: Meteor Lake / ACE register map and helper prototypes shared by MTL, PTL, LNL, and NVL code.
- Key symbols/deps/risks/study notes: Defines subsystem power, interrupt fabric, IPC doorbell, mailbox, ROM-status, and primary-core control registers plus many ROM state codes; exports `mtl_*` interrupt/power/boot/op-setup helpers. Study notes: this is the register-reference companion to `mtl.c`; any ACE-generation bring-up audit will bounce between these two files.
