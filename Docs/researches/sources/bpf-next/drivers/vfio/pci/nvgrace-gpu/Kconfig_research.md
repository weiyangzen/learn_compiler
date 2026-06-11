# Research: sources/bpf-next/drivers/vfio/pci/nvgrace-gpu/Kconfig

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/nvgrace-gpu/Kconfig`
Purpose: build-time toggle for the NVGRACE GPU VFIO PCI driver. Important configuration: `CONFIG_NVGRACE_GPU_VFIO_PCI` is tristate, depends on `ARM64` or `COMPILE_TEST && 64BIT`, and selects `VFIO_PCI_CORE`. Integration role: gates compilation of the dedicated Grace Hopper/Blackwell GPU VFIO path. Risk/study note: architecture dependency is intentional because the feature relies on platform-specific coherent device memory exposure.
