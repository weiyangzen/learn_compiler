# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp2400_input_system_public.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp2400_input_system_public.h`
Public 2400 input-system API declarations. It exposes receiver compression/port/IRQ control, generic register accessors, configuration reset/commit hooks, and many user-facing channel configuration functions for CSI/FIFO/SRAM/XMEM/PRBS/GPFIFO. Dependencies on many opaque types show this header is the main control-plane facade. Study note: it defines a broad API but this subset does not include implementations, so behavior/validation must be traced elsewhere.
