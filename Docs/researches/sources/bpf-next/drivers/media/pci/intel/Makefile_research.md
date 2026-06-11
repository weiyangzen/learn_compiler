# Research: sources/bpf-next/drivers/media/pci/intel/Makefile

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/intel/Makefile`
- Purpose: Intel media PCI build orchestration.
- Important configuration: builds `ipu-bridge.o` under `CONFIG_IPU_BRIDGE`; always descends into `ipu3/` and `ivsc/`; conditionally into `ipu6/`.
- Integration: `ipu-bridge.o` is compiled as a sibling helper library, not inside `ipu3/`.
