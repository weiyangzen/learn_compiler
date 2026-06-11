# Research: sources/bpf-next/drivers/virt/Makefile

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/virt/Makefile`
- Purpose: build orchestration for virtualization drivers.
- Important symbols/config: object selection for `fsl_hypervisor.o`, `vmgenid.o`, always-built subdirs `vboxguest/` and `coco/`, and conditional `nitro_enclaves/` / `acrn/`.
- Dependencies: Kconfig symbols from the virtualization menu and subtrees.
- Integration role: ties enabled virtualization features into the kernel build.
- Risks: `obj-y += vboxguest/` and `obj-y += coco/` mean the subdirs are always descended into, with fine-grained selection happening inside them.
- Study notes: `CONFIG_ACRN_HSM` maps to the `acrn/` subtree, not a single object here.
