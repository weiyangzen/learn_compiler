# Research: sources/bpf-next/drivers/scsi/bfa/bfa_fcpim.h

Source group: `group-003183-3d4a9df89213`
Grouped report: `Docs/researches/groups/group-003183-3d4a9df89213_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_fcpim.h`
- Purpose: public/private interface for the HAL FCP initiator module. It defines the core structs, queue/tag macros, state-machine event enums, limits, and callback/API prototypes consumed by both HAL code and FCS/driver layers.
- Important symbols/configuration: bounds for resource sizing (`BFA_IOIM_MIN/MAX`, `BFA_TSKIM_MIN/MAX`, `BFA_FWTIO_MAX`, `BFA_IO_MAX`), path timeout defaults/max, retry-tag encoding (`BFA_IOIM_RETRY_TAG_OFFSET`, `BFA_IOIM_IOTAG_MASK`, `BFA_IOIM_RETRY_MAX`), and the I/O size-bucket helper `bfa_ioim_get_index()`.
- Core data model: `bfa_fcp_mod_s` owns global FCP resources such as I/O tag queues, ITN table, DMA sense buffers, and the embedded `bfa_fcpim_s`. `bfa_fcpim_s` owns active ITNIM/IOIM/TSKIM arrays, queues, profiling hooks, path timeout, and delete statistics. `bfa_itnim_s`, `bfa_ioim_s`, and `bfa_tskim_s` each carry their own SM function pointer, queues, wait objects, and driver-facing context.
- Dependencies: pulls in `bfa.h`, `bfa_svc.h`, `bfi_ms.h`, `bfa_defs_svc.h`, and `bfa_cs.h`, so this header sits at the seam between core BFA services, firmware ABI definitions, and upper protocol code.
- Integration role: exports attach/ISR/control APIs (`bfa_itnim_*`, `bfa_ioim_*`, `bfa_tskim_*`, `bfa_fcpim_*`) plus callback contracts that upper layers must provide for nexus state, I/O completion, TM completion, and lunmask/throttle operations. `bfa_fcs_fcpim.c` uses these to drive HAL objects from FC session state.
- Risks/study notes: `BFA_IOIM_FROM_TAG` and `BFA_TSKIM_FROM_TAG` macros reference `fcpim` directly rather than the `_fcpim` parameter, so they rely on call-site variable naming and are fragile. Several tag lookup macros use masking instead of bounds checks, which is efficient but makes configuration assumptions important. Read this header first when mapping state/event names seen in `bfa_fcpim.c`.
