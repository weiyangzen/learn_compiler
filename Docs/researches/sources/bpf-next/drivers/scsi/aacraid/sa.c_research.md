# Research: sources/bpf-next/drivers/scsi/aacraid/sa.c

Source group: `group-003171-4af219f359d2`
Grouped report: `Docs/researches/groups/group-003171-4af219f359d2_research.md`

## `sources/bpf-next/drivers/scsi/aacraid/sa.c`
- Purpose: transport/backend for SA/ARM-based controllers using SA doorbells and mailboxes.
- Important symbols: `aac_sa_intr()`, `aac_sa_disable_interrupt()`, `aac_sa_enable_interrupt()`, `aac_sa_notify_adapter()`, `sa_sync_cmd()`, `aac_sa_start_adapter()`, `aac_sa_check_health()`, `aac_sa_ioremap()`, `aac_sa_init()`.
- Dependencies: SA-specific register macros, common queue handlers (`aac_command_normal`, `aac_response_normal`), shared producer submission path `aac_rx_deliver_producer()`, and `aac_init_adapter()`.
- Integration role: defines the `a_ops` table for Mustang/SA boards and plugs them into the same common FIB/queue infrastructure used elsewhere.
- Risks: `aac_sa_restart_adapter()` is a stub returning `-EINVAL`, so higher-level reset support is effectively absent here; init waits for firmware boot but does not negotiate alternate comm styles; IRQ delivery is single-path and legacy-only.
- Study notes: unlike RX/SRC, this backend is comparatively simple and is mostly valuable as a contrast case for older mailbox/doorbell firmware designs.
