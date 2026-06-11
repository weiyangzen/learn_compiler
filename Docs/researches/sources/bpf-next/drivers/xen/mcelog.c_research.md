# Research: sources/bpf-next/drivers/xen/mcelog.c

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/mcelog.c`
Purpose: dom0-only Xen machine-check log collector exposing `/dev/mcelog` and draining Xen MCA queues via a VIRQ.

Important symbols/configuration:
- `xen_mcelog` is the exported userspace buffer with fixed `XEN_MCE_LOG_LEN`.
- `bind_virq_for_mce()` fetches physical CPU metadata and binds `VIRQ_MCA`.
- `xen_mce_work_fn()` drains urgent then non-urgent MCA queues and wakes pollers.
- `convert_log()` translates Xen `mc_info` structures into Linux `struct xen_mce` records.

Dependencies:
- Xen MCA hypercall interface (`HYPERVISOR_mca`), VIRQ binding, and CPU topology info from MCA queries.
- Linux miscdevice, poll, CAP_SYS_ADMIN gating for ioctls.

Integration role:
- Tooling/ops bridge for machine-check diagnostics in dom0.
- Interrupts are serviced asynchronously via workqueue, not directly in the VIRQ handler.

Risks:
- Fixed-size log drops new entries on overflow and sets a flag.
- Conversion assumes the expected `mc_info` record layout and successful APIC-ID match against fetched physical CPU data.
- Only supports full-buffer reads currently.

Study notes:
- The file has two separable halves: `/dev/mcelog` character device plumbing and MCA queue fetch/translation.
- `convert_log()` is the format translation hotspot.
