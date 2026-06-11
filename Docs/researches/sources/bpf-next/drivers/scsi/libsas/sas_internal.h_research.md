# Research: sources/bpf-next/drivers/scsi/libsas/sas_internal.h

Source group: `group-003219-f24d7c81355f`
Grouped report: `Docs/researches/groups/group-003219-f24d7c81355f_research.md`

## `sources/bpf-next/drivers/scsi/libsas/sas_internal.h`
Purpose: internal libsas header declaring cross-file helpers, lightweight inline utilities, and compile-time SATA/SMP feature shims.

Important symbols/configuration:
- `TO_SAS_TASK` / `ASSIGN_SAS_TASK`: store active `sas_task *` in `scsi_cmnd->host_scribble`.
- `struct sas_phy_data`: per-transport PHY hostdata for queued reset/enable operations; contains `event_lock`, parameters/results, and two `sas_work` items.
- Function declarations cover discovery, device registration, SMP, task allocation, work draining, and ATA integration.
- Inline helpers:
  - address matching: `sas_phy_match_dev_addr()`, `sas_phy_match_port_addr()`, `sas_phy_addr_match()`.
  - failure handling: `sas_fail_probe()` logs and unregisters device.
  - `sas_fill_in_rphy()`: maps internal `domain_device` type/protocols into transport `sas_rphy`.
  - `sas_phy_set_target()`: updates transport PHY identify fields from attached device.
  - `sas_alloc_device()` / `sas_put_device()`: initialize and release `domain_device` with list heads, refcount, and `done_lock`.
- `CONFIG_SCSI_SAS_HOST_SMP` and `CONFIG_SCSI_SAS_ATA` gates:
  - missing SMP host support falls back to `bsg_job_done(..., -EINVAL, 0)`.
  - missing ATA support stubs many helpers and emits one-time notices when SATA is encountered.

Dependencies:
- Core SCSI/SAS headers: `scsi_transport_sas.h`, `libsas.h`, `sas_ata.h`.
- Runtime PM because queue-based PHY work uses it elsewhere.

Integration role:
- Shared contract for all libsas implementation files shown here. It exposes internal work/event/task interfaces while hiding external transport details behind inline adapters.

Risks:
- Several inlines cast SAS addresses through `SAS_ADDR(...)` or direct `u64` equality assumptions; this is efficient but couples behavior to address representation macros defined elsewhere.
- Stubbed ATA behavior means non-ATA builds still discover SATA presence but return operational failures; callers must handle that correctly.

Study notes:
- This header is the quickest map of subsystem boundaries: LLDD hooks, transport hooks, discovery, SMP, ATA, and EH interfaces are all visible here.
- `struct sas_phy_data` is the key to understanding why PHY reset/enable requests are serialized through libsas workqueues.
