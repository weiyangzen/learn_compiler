# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_init_fw_funcs.c

Source group: `group-002617-572ffa775b39`
Grouped report: `Docs/researches/groups/group-002617-572ffa775b39_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_init_fw_funcs.c`
- Purpose: builds runtime-init register values and direct hardware programming for queue manager, rate limiting, WFQ, tunnel parsing, GFT filtering, context validation, overlay buffer setup, and firmware string helpers.
- Important symbols: QM sizing/macros (`QM_PQ_MEM_4KB`, `QM_RL_INC_VAL`, `QM_GLOBAL_RL_UPPER_BOUND`), runtime init helpers (`qed_qm_common_rt_init`, `qed_qm_pf_rt_init`, `qed_tx_pq_map_rt_init`, `qed_other_pq_map_rt_init`, `qed_pf_wfq_rt_init`, `qed_vport_rl_rt_init`), stop-command path (`qed_send_qm_stop_cmd`), tunnel/GFT programming helpers, overlay allocation/init/free helpers, `qed_get_protocol_type_str`, `qed_get_ramrod_cmd_id_str`.
- Configuration/constants: many hardware policy defaults live here, including 100Gbps max link speed, RL/WFQ bounds, PBF pure loopback line budget, BTB jumbo/headroom assumptions, and command queue layout.
- Dependencies: uses runtime-init storage macros from `qed_init_ops.h`, direct register access via `qed_wr/qed_rd`, offsets from `qed_iro_hsi.h` and `qed_reg_addr.h`, and many HSI structs/bitfields.
- Integration role: translates driver resource allocation and PF/vport parameters into the runtime arrays and selective immediate GRC writes consumed during HW bring-up and feature configuration.
- Risks: resource math is dense and hardware-specific; bad inputs often return `-1` after partial runtime population; several algorithms assume symmetric TCs and fixed jumbo-frame sizing; `qed_dmae_to_grc()` mutates the caller buffer endian order temporarily on fallback path.
- Study notes: split reading into three themes: QM memory/topology programming, feature toggles (VXLAN/GENEVE/GRE/GFT), and overlay/RDMA assert support. The QM code is mostly “compute register image, store with `STORE_RT_REG`.”
