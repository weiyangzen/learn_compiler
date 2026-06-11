# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_migration.c

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_migration.c`
- Purpose: PF-side VF migration data production/consumption. It saves/restores GuC, GGTT, MMIO, and VRAM state and manages a per-VF ptr-ring used by PF worker and userspace.
- Important symbols: `xe_gt_sriov_pf_migration_*_save/restore()` families per data type; `guc_action_vf_save_restore()` issues PF2GUC save/restore opcodes; ring APIs `*_save_produce()`, `*_save_consume()`, `*_restore_produce()`, `*_restore_consume()` bridge worker/userspace; `xe_gt_sriov_pf_migration_size()` estimates total serialized size.
- Dependencies/integration: tightly coupled with PF control save/restore state machines, config serialization (`ggtt`, `lmem`), packet format (`xe_sriov_packet`), GuC CT/buffer helpers, MMIO VF views, BO migration helpers, waitqueues from device-level SR-IOV migration support.
- Risks: migration support is firmware-gated (`>= 70.54`); GuC save/restore returns counts in dwords and malformed counts are mapped to `-EPROTO`; VRAM handling can chunk up to `512M` per packet and relies on fence completion with fixed timeout; ring-full/ring-empty backpressure correctness is central.
- Study notes: the save path is producer-driven by PF control worker; the restore path is producer-driven by userspace. The `data_remaining` bitmap and `vram_offset` are the core per-save progress trackers.
