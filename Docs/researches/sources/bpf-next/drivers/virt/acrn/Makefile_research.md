# Research: sources/bpf-next/drivers/virt/acrn/Makefile

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/virt/acrn/Makefile`
- Purpose: build composition for the ACRN HSM module.
- Important symbols/config: `obj-$(CONFIG_ACRN_HSM) := acrn.o`; `acrn-y := hsm.o vm.o mm.o ioreq.o ioeventfd.o irqfd.o`.
- Dependencies: subordinate implementation files, only one of which is visible here.
- Integration role: links the HSM pieces into a single module/object.
- Risks: visible file subset is incomplete, so several declared interfaces in the header are implemented elsewhere.
- Study notes: `hsm.o` is the userspace/miscdevice entrypoint; `ioeventfd.o` handles one auxiliary feature.
