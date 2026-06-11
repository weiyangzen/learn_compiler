# Research: sources/bpf-next/drivers/virt/Kconfig

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/virt/Kconfig`
- Purpose: top-level Kconfig menu for virtualization support drivers.
- Important symbols/config: `VIRT_DRIVERS`; options `VMGENID`, `FSL_HV_MANAGER`; nested `source` includes for `vboxguest`, `nitro_enclaves`, `acrn`, and unconditional `coco`.
- Dependencies: some options select or depend on subsystem configs like `FSL_SOC`, `EPAPR_PARAVIRT`.
- Integration role: exposes virtualization driver families under one menu and controls whether subordinate driver menus appear.
- Risks: `coco` is sourced outside the `if VIRT_DRIVERS` block, so confidential-computing options are intentionally not gated by the menu.
- Study notes: `VMGENID` help strongly prefers built-in over module for early RNG reseeding.
