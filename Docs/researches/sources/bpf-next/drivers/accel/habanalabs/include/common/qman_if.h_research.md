# Research: sources/bpf-next/drivers/accel/habanalabs/include/common/qman_if.h

Source group: `group-000987-cba76c8b6af6`
Grouped report: `Docs/researches/groups/group-000987-cba76c8b6af6_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/common/qman_if.h`
- Purpose: defines the software-visible queue-manager descriptor ABI shared with hardware command queues.
- Important symbols: `struct hl_bd` is the primary-queue buffer descriptor with `ptr`, `len`, and `ctl`; `struct hl_cq_entry` is a completion-queue entry carrying one 32-bit `data` word; `HL_BD_SIZE` and `HL_CQ_ENTRY_SIZE` expose ABI sizes.
- Important bitfields: BD software control uses `BD_CTL_REPEAT_VALID_*` and `BD_CTL_SHADOW_INDEX_*`; BD hardware completion encoding uses `BD_CTL_COMP_OFFSET_*` and `BD_CTL_COMP_DATA_*`; CQ entry status uses `CQ_ENTRY_READY_*`, `CQ_ENTRY_SHADOW_INDEX_VALID_*`, and reuses the BD shadow-index field layout.
- Dependencies: only `linux/types.h`, but the little-endian field types (`__le64`, `__le32`) make this an endianness-sensitive hardware interface.
- Integration role: likely consumed by queue-manager, command-processor, and completion-handling code when allocating rings and encoding descriptors.
- Risks: this is a packed hardware ABI without explicit padding attributes, so any layout change is dangerous; software must respect little-endian encoding and the shared shadow-index convention between submission and completion paths.
- Study notes: the `ctl` field is split between software-authored submission metadata and hardware-authored completion metadata, so ownership/lifecycle of descriptor words matters when tracing queue behavior.
