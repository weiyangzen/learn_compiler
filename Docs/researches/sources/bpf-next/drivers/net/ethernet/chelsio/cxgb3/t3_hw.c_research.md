# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/t3_hw.c

Source group: `group-002431-156ab68b6a42`
Grouped report: `Docs/researches/groups/group-002431-156ab68b6a42_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/t3_hw.c`
- Purpose: low-level hardware control layer. It handles adapter preparation/reset, VPD parsing, flash/firmware access, MDIO/PHY operations, interrupt dispatch, TP/ULP/memory configuration, and SGE context programming.
- Important symbols/configuration: `t3_wait_op_done_val()` and `t3_set_reg_field()` are generic register helpers; `mi1_*` and `mi1_ext_*` implement clause 22/45 MDIO access; `t3_get_adapter_info()` and `port_types[]` drive board/PHY selection; `get_vpd_params()` parses EEPROM/VPD; `t3_get_fw_version()`, `t3_check_fw_version()`, `t3_load_fw()` handle firmware storage; `t3_slow_intr_handler()` is the main slow-path interrupt fanout; `t3_sge_init_ecntxt()`, `t3_sge_init_flcntxt()`, `t3_sge_init_rspcntxt()`, `t3_sge_init_cqcntxt()` program SGE hardware contexts; `t3_init_hw()` and `t3_prep_adapter()` are the top-level initialization flows.
- Dependencies: heavy reliance on `regs.h` register macros, `sge_defs.h` field packers, firmware/version macros, PCI/VPD helpers, Linux PHY/MDIO infrastructure, and many external cxgb3 helpers declared in `common.h`.
- Integration role: this file sets up the hardware environment that `sge.c` later drives. In particular, `t3_sge_alloc_qset()` in `sge.c` calls the SGE context-init helpers defined here, and interrupt selection/slow-path handling also comes from here.
- Risks: hardware sequencing is strict. Context writes require exclusive access and busy-bit polling; reset/init paths combine timing-sensitive register writes, calibration, memory partitioning, and firmware/uP readiness checks. Flash writes verify by readback but still operate at sector/page granularity. VPD parsing assumes fixed string encodings and old-card quirks.
- Study notes: read in this order: `t3_prep_adapter()` for discovery/state setup, `t3_init_hw()` for reset-time hardware programming, then the `t3_sge_init_*` helpers to understand how software queue metadata becomes hardware context state.
