# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc7_cfg_regs.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc7_cfg_regs.h`
- Purpose: auto-generated MMIO register address map for Gaudi `TPC7_CFG`, covering TPC7 kernel launch/configuration state and queue-manager-facing mirrors.
- Important symbols/config: dense `#define` block for `KERNEL_TENSOR_[0..15]` and `QM_TENSOR_[0..15]` windows, each with base address, padding, config, and per-dimension size/stride for 5 dims; kernel control registers like `mmTPC7_CFG_KERNEL_KERNEL_BASE_ADDRESS_*`, `TID_BASE/SIZE_DIM_[0..4]`, `KERNEL_CONFIG`, `KERNEL_ID`, `SRF_[0..31]`; runtime/status registers such as `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`, `STATUS`, interrupt cause/mask, LUT base addresses, debug memory, MBIST, rate limits.
- Dependencies: standalone header; intended to be consumed by driver code that performs MMIO reads/writes using these absolute offsets.
- Integration role: this is the authoritative address namespace for programming one TPC engine instance on Gaudi, especially tensor descriptors, launch parameters, sync objects, and low-level diagnostics.
- Risks: no field masks here, only raw offsets, so correctness depends on matching companion mask headers or hardware docs; visible typo in `ICACHE_BASE_ADDERESS_*` becomes ABI-like and must be used consistently; auto-generated file means manual fixes should happen at the generator/source, not here.
- Study notes: the file is structurally split into a “kernel view” and a “QM view”; repeated tensor blocks imply descriptor programming is table-driven in higher layers.
