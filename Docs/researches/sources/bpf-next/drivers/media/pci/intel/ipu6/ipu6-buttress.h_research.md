# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-buttress.h

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-buttress.h`
- Purpose: public interface and state definitions for the buttress control block.
- Important symbols: `struct ipu6_buttress_ctrl` encapsulates per-subdevice power-control register fields; `struct ipu6_buttress_ipc` stores IPC register addresses, completions, and NACK decoding; `struct ipu6_buttress` groups mutexes, constraint list, cached WDT, suspend flag, and reference clock.
- Dependencies: completions, mutexes, IRQ types, SG tables, and forward declarations for device/bus-device.
- Integration role: exposes the services used by bus PM, firmware loading, authentication, IRQ handling, and CSI port setup.
- Risks: API consumers must respect secure/non-secure behavior and DMA mapping ownership; `ref_clk` feeds later PHY and TSC conversions.
- Study notes: the prototypes here map directly to the major control-plane stages: power, auth, TSC, ISR, init/exit.
