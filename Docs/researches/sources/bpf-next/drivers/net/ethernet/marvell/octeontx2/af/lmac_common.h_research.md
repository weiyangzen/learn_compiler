# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/lmac_common.h

Source group: `group-002533-0d77d91815c3`
Grouped report: `Docs/researches/groups/group-002533-0d77d91815c3_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/lmac_common.h`
- Purpose: common CGX/RPM MAC abstraction layer for AF code.
- Important symbols/config: `struct lmac` holds per-port command/link/filter state; `struct mac_ops` is the hardware-variant vtable; `struct cgx` is the top-level MAC block object. Exported helpers are `cgx_write()`, `cgx_read()`, `lmac_pdata()`, `cgx_fwi_cmd_send()`, `cgx_fwi_cmd_generic()`, `is_lmac_valid()`, and `rpm_get_mac_ops()`.
- Dependencies: includes `rvu.h` and `cgx.h`; uses shared types like `struct cgx_link_user_info`, `struct cgx_event_cb`, and bitmap/resource helpers.
- Integration role: AF mailbox and link-management paths can target either CGX or RPM via one interface, with register offsets, interrupt model, stats counts, and control operations selected through `mac_ops`.
- Risks: concurrency is spread across `cmd_lock`, `event_cb_lock`, and `cgx->lock`; this header documents the locks but does not enforce ordering. Function-pointer completeness is critical because MAC-family behavior is dispatched indirectly.
- Study notes: the comments explain the main CGX vs RPM differences: CSR offsets, interrupt source, LMAC numbering, stats layout, and lane topology.
