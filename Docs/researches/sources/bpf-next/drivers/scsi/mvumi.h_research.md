# Research: sources/bpf-next/drivers/scsi/mvumi.h

Source group: `group-003246-f7d2ddc58b43`
Grouped report: `Docs/researches/groups/group-003246-f7d2ddc58b43_research.md`

## `sources/bpf-next/drivers/scsi/mvumi.h`
- Purpose: protocol, register, frame, handshake, and driver-state definitions for `mvumi`.
- Important symbols/configuration:
  - Device IDs, version constants, and queue/result enums.
  - `struct mvumi_hw_regs`: normalized register map plus per-chip interrupt/list bit definitions.
  - On-wire/on-DMA formats: `mvumi_msg_frame`, `mvumi_rsp_frame`, `mvumi_sgl`, `mvumi_dyn_list_entry`, handshake pages `mvumi_hs_page{1..4}`.
  - Driver state: `struct mvumi_hba`, `mvumi_cmd`, `mvumi_tag`, `mvumi_res`, `mvumi_device`, `mvumi_instance_template`.
  - Capability flags: compact SG, host PRD, dynamic source mode, new queue-depth encoding.
  - SGL access macros: `sgd_getsz`, `sgd_setsz`, `sgd_inc` adapt to compact vs normal SG descriptors.
- Dependencies:
  - Relies on kernel SCSI constants/types and DMA address width.
  - Exposes `extern struct timezone sys_tz`, which is used during handshake host-info page generation.
- Integration role: this header defines the firmware-facing ABI and the driver’s internal bookkeeping model. `mvumi.c` largely manipulates these structures directly rather than hiding them behind helper layers.
- Risks:
  - Bitfield-heavy and layout-sensitive structures mean firmware ABI compatibility is critical.
  - `sgd_*` macros alter pointer arithmetic based on capabilities; any mismatch with firmware expectations corrupts SG parsing.
  - `mvumi_hba` aggregates many lifetimes and synchronization domains, so field ownership is easy to blur.
- Study notes:
  - Keep this open while reading `mvumi.c`; many behaviors are encoded by flags and frame fields rather than comments.
  - The handshake pages are the key to understanding initialization and why queue memory is laid out/aligned the way it is.
