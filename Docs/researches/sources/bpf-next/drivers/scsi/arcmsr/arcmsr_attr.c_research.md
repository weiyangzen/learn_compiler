# Research: sources/bpf-next/drivers/scsi/arcmsr/arcmsr_attr.c

Source group: `group-003177-cf7d963c06e8`
Grouped report: `Docs/researches/groups/group-003177-cf7d963c06e8_research.md`

## `sources/bpf-next/drivers/scsi/arcmsr/arcmsr_attr.c`
- Purpose: exports Areca driver state and firmware mailbox access through sysfs, including binary message channels and read-only host attributes.
- Important symbols: binary sysfs handlers `arcmsr_sysfs_iop_message_read/write/clear`, setup/teardown helpers `arcmsr_alloc_sysfs_attr()` / `arcmsr_free_sysfs_attr()`, and the `host_*` device attributes for driver/firmware metadata and counters.
- Dependencies: `AdapterControlBlock` ring-buffer fields and flags from `arcmsr.h`, helper functions implemented elsewhere (`arcmsr_write_ioctldata2iop`, `arcmsr_Read_iop_rqbuffer_data`, `arcmsr_clear_iop2drv_rqueue_buffer`, `arcmsr_get_iop_rqbuffer`), sysfs binary-file API, circular-buffer macros, and capability checks.
- Integration role: user/admin control surface. It bridges firmware message queues into userspace-visible `mu_read`, `mu_write`, and `mu_clear`, and exposes host state like firmware model/version and reset/abort counters.
- Risks: binary message transport is stateful and lock-sensitive; write path returns `0` to mean “retry” when the firmware queue is busy; only `CAP_SYS_ADMIN` gates raw message access; queue overflow recovery relies on flag-driven retry logic.
- Study notes: the read/write handlers manipulate software shadow ring buffers, not MMIO directly, except when nudging helper routines to synchronize with firmware. The attribute group exported through `arcmsr_host_groups` is the stable discovery surface for general monitoring.
