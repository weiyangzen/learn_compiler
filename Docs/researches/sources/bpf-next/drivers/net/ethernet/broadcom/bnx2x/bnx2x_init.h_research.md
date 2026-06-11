# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_init.h

Source group: `group-002406-2a493abd0b81`
Grouped report: `Docs/researches/groups/group-002406-2a493abd0b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_init.h`
Purpose: initialization-time definitions and helpers for chip bring-up, queue manager configuration, congestion-management parameter synthesis, ILT metadata, and parity control.

Important symbols/configuration: the init-script virtual ISA is defined by `OP_*` opcodes, `union init_op`, init phases (`PHASE_*`), modes (`MODE_*`), and blocks (`BLOCK_*`). Queue/COS helpers are `bnx2x_map_q_cos()` and `bnx2x_dcb_config_qm()`. Congestion management is parameterized by `cmng_init_input` and synthesized via `bnx2x_init_max()`, `bnx2x_init_min()`, `bnx2x_init_fw_wrr()`, `bnx2x_init_safc()`, and `bnx2x_init_cmng()`. ILT bookkeeping is represented by `ilt_line`, `ilt_client_info`, and `bnx2x_ilt`. Parity handling uses the large static `bnx2x_blocks_parity_data[]` table plus `bnx2x_disable_blocks_parity()`, `bnx2x_clear_blocks_parity()`, and `bnx2x_enable_blocks_parity()`.

Dependencies: uses many external register macros (`QM_REG_*`, `MISC_REG_*`, block register names), device predicates/macros (`CHIP_IS_E*`, `INIT_MODE_FLAGS`, `BP_PORT`, `REG_RD/REG_WR`), and types from `bnx2x_hsi.h` such as `priority_cos`, `cmng_*`, and traffic/COS enums.

Integration role: this header defines the abstract init-program format and also contains runtime helper logic that translates policy/configuration into hardware register programming. It is the companion to the firmware init blobs described by `bnx2x_fw_file_hdr.h` and replayed by `bnx2x_init_ops.h`.

Risks: heavy dependence on compile-time macros and chip-family branches. Wrong mode flags or chip detection would program incorrect queue maps, parity masks, or fairness thresholds. The congestion formulas encode hardware assumptions numerically; changing constants requires understanding the underlying scheduler math. `BLOCK_OPS_IDX` is defined twice identically, which is harmless but signals low-noise maintenance debt.

Study notes: split study into three pieces: init-script metadata, live helper routines, and parity tables. The inline QM/DCB helpers are the most behaviorally important code here.
