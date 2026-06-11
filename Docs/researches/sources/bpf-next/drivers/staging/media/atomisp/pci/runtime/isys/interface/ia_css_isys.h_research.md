# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/interface/ia_css_isys.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/isys/interface/ia_css_isys.h`
- Main public interface for the virtual input system / CSI receiver / resource managers.
- It exposes lifecycle (`ia_css_isys_init/uninit`), CSI RX stream registration, format/compression conversion, RX IRQ control, virtual-stream creation/configuration, and several resource managers (CSI backend LUTs, ibuf, DMA channels, stream2mmio SIDs).
- Integration note: this header is the umbrella contract for the 2400/2401 split implementations and their resource allocators.
