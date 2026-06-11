# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc4_cfg_regs.h

Source group: `group-000999-cc638b7a681a`
Grouped report: `Docs/researches/groups/group-000999-cc638b7a681a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc4_cfg_regs.h`
Auto-generated MMIO address map for the Gaudi `TPC4_CFG` block. It is a pure preprocessor header: include guard plus `#define` constants, no structs, helpers, or bitfield descriptions.

Important symbols/configuration:
- `mmTPC4_CFG_KERNEL_TENSOR_{0..15}_*` and `mmTPC4_CFG_QM_TENSOR_{0..15}_*` define repeated tensor descriptor slots with low/high base address, padding, config, and 5 dimension size/stride pairs.
- `mmTPC4_CFG_KERNEL_*` after tensor slots covers sync object messaging, kernel base address, TID base/size for 5 dims, kernel config/id, and `SRF_0..31`.
- Later registers expose execution/control state such as `TPC_CMD`, `TPC_EXECUTE`, `TPC_STALL`, interrupt cause/mask, rate limiting, LUT base addresses, debug memory, inflight counters, and MBIST controls.

Dependencies/integration role:
- Intended to be consumed by Gaudi driver code that programs TPC4 through raw register reads/writes; this file only provides offsets.
- Depends on companion headers elsewhere for register field meanings and on the driver’s MMIO access layer.

Risks:
- Auto-generated ABI surface: manual edits will diverge from hardware spec.
- Many 64-bit resources are split into `_LOW`/`_HIGH`; programming order and atomicity are not documented here.
- Macro spellings like `ICACHE_BASE_ADDERESS` and `IRQ_OCCOUPY_CNTR` are part of the published interface and cannot be “cleaned up” locally without breaking users.
- Layout is highly repetitive, so using the wrong TPC instance header or wrong tensor index is an easy integration bug.

Study notes:
- The file is organized as large repeated register banks; understanding one tensor slot explains all 16.
- `KERNEL_*` and `QM_*` regions appear structurally mirrored, suggesting two programming contexts within the same TPC config block.
- No semantic comments or bit masks are present, so this file is best read alongside code that actually writes these registers.
