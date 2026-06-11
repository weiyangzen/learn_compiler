# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/Makefile

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/Makefile`
- Purpose: defines the object composition for the IPU6 core and ISYS modules.
- Important configuration: `intel-ipu6-y` builds the PCI/core stack (`ipu6.o`, bus, DMA, MMU, buttress, CPD, FW-com); `intel-ipu6-isys-y` builds the input-system stack (CSI2, FW-isys, video/queue/subdev, PHY backends).
- Dependencies: both final modules are gated by `CONFIG_VIDEO_INTEL_IPU6`.
- Integration role: shows the architectural split: core/services in `intel-ipu6.ko`, capture pipeline in `intel-ipu6-isys.ko`.
- Risks: object ordering can matter for symbol resolution and init expectations, especially for exported helpers across core/ISYS.
- Study notes: good roadmap for reading order; the provided subset covers most reusable core plumbing and several ISYS backends.
