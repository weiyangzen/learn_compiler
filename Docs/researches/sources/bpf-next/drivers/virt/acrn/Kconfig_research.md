# Research: sources/bpf-next/drivers/virt/acrn/Kconfig

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/virt/acrn/Kconfig`
- Purpose: Kconfig entry for the ACRN Hypervisor Service Module.
- Important symbols/config: `ACRN_HSM` tristate, depends on `ACRN_GUEST`, selects `EVENTFD`.
- Dependencies: intended only for ACRN privileged Service VMs.
- Integration role: build-time gate for the userspace-facing HSM misc device and its hypervisor management logic.
- Risks: help text makes clear it should not be used for ordinary ACRN guest operation.
- Study notes: module name is `acrn`.
