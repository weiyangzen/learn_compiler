# Research: sources/bpf-next/include/linux/comedi/comedidev.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/comedi/comedidev.h`
- Purpose: primary kernel-internal COMEDI core header. It defines the main device, subdevice, async-buffer, and driver structs, plus a large set of helpers for commands, ranges, buffering, firmware loading, resource requests, and registration.
- Important symbols/configuration: `struct comedi_subdevice` is the key per-function-unit object with instruction handlers, async command hooks, buffer/DMA config, range/maxdata metadata, and readback state; `struct comedi_async` models the ring-buffer pipeline with write/munge/read counts and callbacks; `struct comedi_driver` defines attach/detach/auto_attach and board-name matching; `struct comedi_device` aggregates lifetime, hardware resources, subdevices, default read/write subdevices, and driver hooks.
- Dependencies: broad kernel infrastructure including DMA mapping, locking, completions, kref, and COMEDI UAPI types. Several helpers also interoperate with `comedi_8254`.
- Integration role: every kernel COMEDI driver is built around these structs and helper APIs. This header is effectively the internal COMEDI subsystem ABI.
- Risks: the async-buffer invariants are subtle and carefully documented; handlers may be called in many states, including detach/error cleanup. Many fields are partly initialized by core and partly by drivers, so ownership boundaries matter. A large amount of behavior is encoded through function pointers and flags.
- Study notes: the long comments are essential. Focus first on the lifecycle of `comedi_device`/`comedi_subdevice`, then on `comedi_async` count semantics, then on helper families such as trigger validation, buffer management, and resource allocation.
