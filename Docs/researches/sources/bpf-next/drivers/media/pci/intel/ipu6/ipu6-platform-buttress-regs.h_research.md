# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-platform-buttress-regs.h

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-platform-buttress-regs.h`
- Purpose: register and bitfield definitions for the buttress/power-management/security block shared by IPU6 subsystems.
- Key symbols/config: frequency-control registers, power-state FSM masks, IPC doorbell/status registers, ISR bits, TSC control registers, and security/authentication flags are defined here.
- Dependencies/integration/risks: used by PCI core and buttress logic to authenticate firmware, manage power, and synchronize timestamps; many values are hardware-ABI constants, so mistakes here are systemic; the file mixes generic and platform-specific aliases, so consumers need to pick the right family-specific constant.
