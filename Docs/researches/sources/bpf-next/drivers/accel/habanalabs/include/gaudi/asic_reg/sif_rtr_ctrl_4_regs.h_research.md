# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_4_regs.h

Source group: `group-000996-a0fece11c2de`
Grouped report: `Docs/researches/groups/group-000996-a0fece11c2de_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_4_regs.h`
Auto-generated MMIO register map for Gaudi `SIF_RTR_CTRL_4`, exposed as preprocessor address constants only. The file is purely declarative: no types, no helpers, no includes beyond its own guard, so its entire value is the numeric ABI between driver code and ASIC register layout.

Important symbol groups are visible by naming:
`PERM_SEL`; `HBM_POLY_H3_*` and `SRAM_POLY_H3_*` polynomial tables; `SCRAM_*`; `RL_*_{EN,SAT,RST,TIMEOUT,RED}` for HBM/PCI/SRAM; `E2E_*` enable/size/counter set/wrap/count registers; `NON_LIN_EN`, `NL_*` bank/offset selectors; large `RANGE_SEC_*` and `RANGE_PRIV_*` arrays split by `AW` and `AR`; hit-report registers; and `RGL_*` config/latency/token/bank/watchdog registers. The register naming strongly suggests this block configures routing, access-window enforcement, non-linear address mapping, and per-target instrumentation for HBM/PCI/SRAM traffic.

Integration role: downstream Gaudi driver code will include this header to program instance 4 of a repeated router-control block. The layout is instance-stable and address-stable; compared with neighboring instance headers, the whole block appears cloned with a base stride of `0x100000`, which is useful when studying multi-instance hardware blocks. Main risks are using the wrong instance header, stale auto-generated values versus RTL/spec, and misprogramming long indexed tables such as `RANGE_*` and `NL_*` where off-by-one errors would silently target the wrong register. Study note: treat prefixes as functional clusters and compare against `sif_rtr_ctrl_5/6/7_regs.h` first, because the repetition makes the instance-local differences easy to isolate.
