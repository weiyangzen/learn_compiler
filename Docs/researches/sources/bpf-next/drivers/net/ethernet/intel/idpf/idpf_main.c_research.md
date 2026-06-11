# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_main.c

Source group: `group-002510-8e70944d26b0`
Grouped report: `Docs/researches/groups/group-002510-8e70944d26b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_main.c`
- Purpose: PCI driver entry/exit layer. It detects PF vs VF mode, configures BAR mappings and workqueues, kicks off async initialization via the reset/event path, and tears everything down on remove/shutdown.
- Important symbols: `idpf_get_device_type` probes BAR0 mailbox behavior to distinguish PF/VF for class-matched devices; `idpf_dev_init` selects PF or VF `dev_ops`; `idpf_probe` allocates the adapter, workqueues, mutexes, hardware mappings, and schedules `vc_event_task`; `idpf_remove` and `idpf_shutdown` stop queued work, deinit virtchnl/mailbox state, unregister stale netdevs, and free adapter-owned objects.
- Dependencies/integration: depends on `idpf_lib` work tasks and lifecycle helpers, PCI managed resource APIs, `idpf_lan_vf_regs.h` for VF probing, and device-specific `reg_ops`/`static_reg_info`.
- Risks/study notes: PF/VF detection writes a sentinel to the mapped `VF_ARQBAL` location, so correctness depends on that register being safely writable on VFs and inert on PFs; probe intentionally defers most substantive bringup to workqueues, so error handling is split between immediate probe cleanup and later `init_task` unwinding.
