# Research: sources/bpf-next/drivers/crypto/ccp/sev-dev.c

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/sev-dev.c`
- Purpose: main SEV/SEV-ES/SEV-SNP userspace and firmware control plane. It manages `/dev/sev`, PSP command submission, SNP page-state handling, INIT/SHUTDOWN, firmware update, legacy-command buffer mediation under SNP, HV-fixed pages, and several ioctl services.
- Important symbols: global `sev_cmd_mutex`; command path `__sev_do_cmd_locked()`/`sev_do_cmd()`; SNP helpers (`snp_reclaim_pages`, `rmp_mark_pages_firmware`, legacy `cmd_buf_desc` mapping, HV-fixed list management); init/shutdown flows (`__sev_snp_init_locked`, `__sev_platform_init_locked`, `__sev_snp_shutdown_locked`); ioctl handlers for platform status, cert/key flows, GET_ID, SNP config/commit/VLEK.
- Dependencies/integration: depends on `psp_master`, PSP register vdata, x86 SEV/SNP helpers, firmware loading, iomem/e820 walking, panic notifiers, TIO init via `sev_tsm_init_locked()`, and exported interfaces consumed elsewhere in the kernel.
- Risks: this file mixes ioctl ABI, firmware protocols, memory-encryption page-state transitions, and lifecycle state machines. The SNP legacy-command compatibility path is especially delicate because it may allocate bounce buffers, rewrite command-buffer physical pointers, and transition multiple page states around a single firmware call.
- Study notes: read in layers: command transport, platform init/shutdown, SNP page-state helpers, then ioctl entrypoints. The `cmd_buf_desc` logic is central to understanding how legacy SEV commands still work after SNP init.
