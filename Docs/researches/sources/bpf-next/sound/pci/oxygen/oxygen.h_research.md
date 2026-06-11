# Research: sources/bpf-next/sound/pci/oxygen/oxygen.h

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/oxygen.h`
Core public interface for the Oxygen helper library and card drivers. It defines PCM channel indices, device-config flags, `OXYGEN_PCI_SUBID` helpers, the extensible `struct oxygen_model` callback table, the main `struct oxygen` runtime state, and function prototypes for I/O, PCM, mixer, probe, and persistence helpers. This file is the architectural center: every card model plugs behavior into `oxygen_model`, so study callback lifetimes and lock-bearing fields (`reg_lock`, `mutex`, `interrupt_mask`, `streams`) early.
