# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc0_cfg_regs.h

Source group: `group-000997-5f99aad84409`
Grouped report: `Docs/researches/groups/group-000997-5f99aad84409_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc0_cfg_regs.h`
- Auto-generated register-address map for the same `TPC0_CFG` block. Every `mmTPC0_CFG_*` symbol is a fixed MMIO offset/address.
- The address layout is highly regular. `KERNEL_TENSOR_0..15` occupy a dense contiguous region, each tensor consuming registers for base address, padding, config, and five dimension `(size, stride)` pairs. The same pattern later repeats for `QM_TENSOR_0..15`.
- After the kernel tensor window, the file maps kernel-scoped execution state: sync object registers, kernel base address, TID base/size for dimensions 0..4, `KERNEL_CONFIG`, `KERNEL_ID`, and 32 scalar register file slots `mmTPC0_CFG_KERNEL_SRF_0..31`.
- The middle/global part of the block contains operational registers such as `ROUND_CSR`, `PROT`, `STATUS`, `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`, rate-limit registers, interrupt cause/mask, AXI user fields, LUT bases, TSB/debug memory registers, counters, and MBIST registers.
- The QM shadow/configuration region starts at `mmTPC0_CFG_QM_TENSOR_0_BASE_ADDR_LOW` and mirrors the kernel tensor/kernel-context structure, ending with `mmTPC0_CFG_QM_SRF_0..31`.
- Dependency is the inverse of the masks header: these addresses require [`tpc0_cfg_masks.h`](sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc0_cfg_masks.h) to interpret field packing correctly.
- Integration role: this file is the raw MMIO map that higher-level driver code uses for register writes, polling, and status inspection. It is binary-tooling relevant because the numeric addresses are the actual hardware interface.
- Risks: because the file is flat and repetitive, incorrect indexing or choosing the wrong bank (`KERNEL_*` vs `QM_*`) is easy. The split 64-bit address pattern also means software must maintain write ordering and width correctness externally. There are visible holes/jumps in the map, so consumers should not assume simple linear array arithmetic unless the exact stride is verified.
- Study notes: read this file together with the masks file, not alone. The fastest way to navigate it is by grouping symbols into banks: kernel tensors, kernel execution context, TPC-global controls, MBIST/debug, then QM tensors and QM execution context.
