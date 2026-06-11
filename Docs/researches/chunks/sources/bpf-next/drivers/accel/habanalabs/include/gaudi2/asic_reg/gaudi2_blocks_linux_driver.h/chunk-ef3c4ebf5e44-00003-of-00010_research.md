## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`

Purpose: this chunk is a generated MMIO register-map header for Gaudi2 Linux driver blocks. It exposes only preprocessor constants, mapping hardware block names to physical base addresses plus companion `_MAX_OFFSET` and `_SECTION` metadata. The visible span covers large parts of `DCORE0` and `DCORE1`, including routers (`RTR*`), SRAM banks/debug counters, `EDMA*`, `DEC*`/`VDEC*`, `TPC*`, `HMMU*`, `MME*`, sync manager, and HIF blocks.

Important symbols/configuration:
- Naming pattern is consistent and ABI-relevant:
  - `mm<block>_BASE` gives the block base address, e.g. `mmDCORE0_RTR3_CTRL_BASE`.
  - `<block>_MAX_OFFSET` describes the reachable register range for that block view.
  - `<block>_SECTION` appears to classify or size the containing region used by driver tooling/codegen.
- Repeated sub-block families show hardware structure:
  - Router blocks: `CTRL`, `H3`, `MSTR_IF_*`, `ADD_DEC_*`, LL stats, transaction stats, debug address windows.
  - SRAM blocks: `BANK`, `RTR`, multiple `DBG_CNT_*` counters for HBW/LBW paths.
  - Queue-manager blocks: `QM_DCCM`, `QM_ARC_AUX`, `QM_QMAN_WR64_BASE_ADDR0..15`, AXUSER, debug, CGM.
  - TPC config blocks expose dense tensor/kernel/QM programming windows such as `CFG_KERNEL_TENSOR_0..15`, `CFG_QM_TENSOR_0..15`, sync objects, and AXUSER.
  - MME control is split into `CTRL_LO` and `CTRL_HI` with shadowed programming groups for tensors and AGU channels.

Dependencies: there are no functions or structs here; dependencies are entirely downstream. Driver C code must include this header and use these macros for MMIO register addressing, register dumps, debug tooling, firmware bring-up, and block-specific initialization. The chunk itself depends on the C preprocessor and naming conventions staying stable across generated headers.

Integration role: this file is a canonical address catalog for low-level habanalabs Gaudi2 support. It bridges generated ASIC address definitions into Linux driver code, so any consumer that reads/writes hardware registers is effectively coupled to these macro names and numeric values.

Risks:
- This is clearly machine-generated and extremely repetitive; manual edits are high-risk because a single wrong constant silently corrupts register access.
- Several visible entries look suspicious and are worth verification against the generator/spec:
  - `mmDCORE1_TPC0_CFG_KERNEL_TENSOR_0_BASE` is followed by `#define DCORE1_TPC0_QM_SPECIAL_SECTION 0x1800`, which does not match the surrounding `CFG_*` naming.
  - The same pattern repeats for `TPC1` through `TPC5`.
  - `DCORE1_TPC5_MSTR_IF_SPECIAL_SECTION 0x23180` is a strong outlier versus nearby `MSTR_IF_SPECIAL_SECTION` values.
- Some `_SECTION` values are smaller or otherwise non-obviously related to the corresponding `_MAX_OFFSET`; if `_SECTION` is used as a size/stride elsewhere, consumers need to understand its exact semantics rather than assume it matches the accessible span.

Study notes:
- Treat this as generated hardware metadata, not hand-authored logic.
- Learn the macro grammar first; once understood, the file can be navigated by block family rather than line-by-line.
- For follow-up study, compare one block family across units, e.g. `DCORE0_RTR3` to `DCORE0_RTR7`, then `DCORE1_RTR0` onward, to confirm the replication pattern.
- Pay special attention to TPC `CFG_*`, MME shadow programming groups, and queue-manager `WR64_BASE_ADDR*` windows, since those look most likely to be consumed by command submission or kernel launch code.
