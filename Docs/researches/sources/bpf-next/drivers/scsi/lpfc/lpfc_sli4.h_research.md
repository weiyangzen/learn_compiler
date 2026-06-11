# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_sli4.h

Source group: `group-003230-c0143aa3a20e`
Grouped report: `Docs/researches/groups/group-003230-c0143aa3a20e_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_sli4.h`
- Purpose: SLI-4-specific LPFC header covering queue topology, HBA register mappings, resource pools, FCF discovery state, and exported SLI-4 operations.
- Important symbols/config: `struct lpfc_queue` models EQ/CQ/WQ/MQ/RQ instances, queue geometry, MMIO doorbells, work items, and stats; `struct lpfc_sli4_hdw_queue` groups per-hardware-queue I/O resources; `struct lpfc_sli4_hba` is the top-level SLI-4 device state with register windows, queues, resource bitmaps/lists, affinity info, and function pointers for doorbell operations. Queue sizing defaults and thresholds (`LPFC_*_DEF_COUNT`, poll limits, notify intervals) are all here.
- Dependencies: Linux IRQ polling, cpufreq, workqueues, timers, cpumasks, MMIO register access, plus many LPFC hardware/register types from other headers.
- Integration role: this header is the concrete SLI-4 contract used by queue setup/teardown, interrupt handling, FCF management, XRI/RPI allocation, and fast-path FCP/NVMe I/O.
- Risks: large mutable shared state across IRQ, poll, worker, and timer contexts; IF-type-specific register layouts are selected indirectly through function pointers and unions; queue/resource bookkeeping spans lists, counters, and bitmaps, so drift between them is a likely failure mode.
- Study notes: start with `enum lpfc_sli4_queue_type/subtype`, then map `lpfc_sli4_queue_setup()`/`*_create()` prototypes onto the fields in `lpfc_sli4_hba`. The inline helpers `lpfc_sli4_qe()` and `lpfc_sli4_unrecoverable_port()` are small but important for queue entry addressing and failure detection.
