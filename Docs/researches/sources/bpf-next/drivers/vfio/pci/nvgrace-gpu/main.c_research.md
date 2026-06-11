# Research: sources/bpf-next/drivers/vfio/pci/nvgrace-gpu/main.c

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/nvgrace-gpu/main.c`
Purpose: specialized VFIO PCI driver for NVIDIA Grace Hopper/Blackwell GPUs that expose CPU-coherent device memory, including fake BAR emulation, direct memory mmap/read/write, PFN registration, reset readiness handling, and dmabuf physical range export. Important symbols: `mem_region`, `nvgrace_gpu_pci_core_device`, fake BAR config emulation (`*_config_emu`), custom mmap fault handlers, memory mapping helpers, ACPI property fetch/init helpers, MIG hardware bug split (`usemem` vs `resmem`), and alternate `vfio_device_ops`/`vfio_pci_device_ops`. Dependencies/integration: builds on `vfio_pci_core`, PCI DVSEC/ACPI/device-property APIs, runtime PM, PFN address-space registration, and PCI AER reset notifications. Risks/study notes: exposes nonstandard BAR semantics and memory attributes, so offset/size validation and cacheability distinctions are critical; `reset_done`/device-ready polling protects against post-reset RAS noise and must stay synchronized with VFIO memory locking.
