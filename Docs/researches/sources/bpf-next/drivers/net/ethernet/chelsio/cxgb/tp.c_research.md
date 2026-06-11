# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/tp.c

Source group: `group-002429-712b212ba959`
Grouped report: `Docs/researches/groups/group-002429-712b212ba959_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/tp.c`
- Purpose: minimal T1 Transport Processor control layer covering initialization, reset, interrupt masking/acknowledgment, and checksum offload toggles.
- Important symbols/configuration: `tp_init()` programs `A_TP_IN_CONFIG`, `A_TP_OUT_CONFIG`, `A_TP_GLOBAL_CONFIG`, and T2-only pause deadlock avoidance via `A_TP_TX_DROP_CONFIG` with `DROP_MSEC`/`DROP_PKTS_CNT`. `struct petp` just wraps the adapter pointer.
- Dependencies: `common.h`, `regs.h`, `tp.h`, optional FPGA register definitions. Relies on MMIO register constants/macros like `F_TP_*`, `V_*`, and `t1_is_asic()/is_T2()`.
- Integration role: adapter-wide TP submodule used by `subr.c` during module init/reset and interrupt enable/disable. API is intentionally narrow.
- Risks: `t1_tp_intr_handler()` only acks and returns, with no substantive decoding for ASIC TP interrupts; `t1_tp_create()` ignores `tp_params *p`; FPGA support explicitly treats TP interrupts as unsupported, so behavior is split and easy to overlook.
- Study notes: this file is more control-plane than protocol implementation. Real TP behavior likely lives elsewhere; here the key value is register programming order and feature toggles.
