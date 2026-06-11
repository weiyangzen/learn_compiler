# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf_common.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf_common.c`
- Shared VF netdev lifecycle layer: suspend/resume/remove, reset/reinit flow, mailbox-based Rx mode programming, VF open/close, watchdog link maintenance, and MSI-X IRQ request.
- Key routines: `wxvf_open`, `wxvf_close`, `wx_reset_vf`, `wx_set_rx_mode_vf`, `wxvf_watchdog_update_link`, `wx_request_msix_irqs_vf`, `wxvf_init_service`.
- Depends on VF mailbox helpers (`wx_vf.c`), VF ring/interrupt configuration (`wx_vf_lib.c`), and common lib functions like `wx_setup_resources`, `wx_free_irq`, `wx_service_timer`.
- Risks/study notes: link-update/reset behavior is flag-driven (`WX_FLAG_NEED_UPDATE_LINK`, `WX_FLAG_NEED_DO_RESET`) and serialized with `reset_lock`; `wx_set_rx_mode_vf` duplicates xcast-mode selection logic but ultimately uses mailbox requests, so PF capability/API mismatch can silently reduce behavior.
