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

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc4_qm_regs.h`
Auto-generated register address map for `TPC4_QM`, labeled `Prototype: QMAN`. It exposes queue-manager and command-processor register offsets only.

Important symbols/configuration:
- Global queue-manager control/status lives in `GLBL_*` registers: config, protection, error config, secure/non-secure props, status, and message enables.
- Producer queue state is grouped under `PQ_*` for 4 queues: base low/high, size, producer/consumer indices, config, ARUSER, and status.
- Completion queue state is under `CQ_*` for 5 queues: config, ARUSER, status, pointer low/high, transfer size, control, and IFIFO counts.
- Command processor and DMA/fence plumbing is under `CP_*`: message base addresses, LDMA offsets, fence read/count registers, current instruction pointers, barrier config, debug, and AXI user fields.
- Arbitration/backpressure is under `ARB_*`: weights, credits, master/slave routing, error state, and choice fullness.
- Tail registers include CGM/local-range/rate-limit/indirect-gateway/error-address controls.

Dependencies/integration role:
- Driver code can use these offsets to configure scheduling, queue memory, completion handling, DMA message emission, and arbitration for TPC4 work submission.
- The header itself has no dependency beyond the preprocessor; real meaning depends on field definitions elsewhere.

Risks:
- No bit layouts are provided, so register meaning must be sourced from companion definitions or programming code.
- Numerous replicated queue families (`PQ`, `CQ`, `CP`) raise indexing mistakes.
- Misspellings like `CHOISE` are hardware-header ABI and must be preserved.
- Secure/non-secure property registers suggest privilege-sensitive programming, but enforcement semantics are not visible here.

Study notes:
- The address ranges are clustered by subsystem, which makes it easier to map driver code to hardware responsibilities.
- `PQ`/`CQ`/`CP`/`ARB` naming gives a usable mental model even without field docs: submission, completion, command execution, and arbitration.
- Comparing with later TPC QM headers shows this is a template layout instantiated at a TPC4-specific base.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc5_cfg_regs.h`
This is the `TPC5_CFG` counterpart to the TPC4 config header: same auto-generated structure, different base addresses. It is another raw MMIO offset table with no executable logic.

Important symbols/configuration:
- Repeats the same families as TPC4: `KERNEL_TENSOR_{0..15}_*`, kernel sync/base/TID/config/id, `SRF_0..31`, execution/debug/interrupt/rate-limit/LUT/MBIST registers, then mirrored `QM_TENSOR_{0..15}_*`, QM sync/base/TID/config/id, and `QM_SRF_0..31`.
- The first visible base moves from `0xF06400` in TPC4 to `0xF46400` here, indicating a per-instance register window shift.

Dependencies/integration role:
- Serves the same integration purpose as `tpc4_cfg_regs.h`, but for the TPC5 hardware instance.
- Consumer code can likely share programming logic and swap only the instance-specific header/base selection.

Risks:
- The near-identical layout across TPC4/TPC5 makes wrong-header inclusion or wrong base constant selection a realistic bug.
- Split `_LOW`/`_HIGH` addresses and many repeated dim/stride registers still require careful ordering by caller code.
- Typographical macro names remain part of the interface and should not be normalized.

Study notes:
- Treat this as a clone of TPC4 CFG with a +`0x400000` block offset.
- If researching driver behavior, focus on common register families rather than re-reading every repeated define.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc5_qm_regs.h`
Auto-generated queue-manager address map for `TPC5_QM`. Structurally it matches `TPC4_QM` and differs primarily by base address placement.

Important symbols/configuration:
- Same subsystem partitioning as TPC4 QM: `GLBL_*`, `PQ_*`, `CQ_*`, `CP_*`, `ARB_*`, then CGM/local-range/rate-limit/indirect-gateway/error registers.
- Base addresses advance from `0xF08000` in TPC4 QM to `0xF48000` here, consistent with a per-TPC instance stride.

Dependencies/integration role:
- Provides the address constants needed by queue-management and work-submission code targeting TPC5.
- The layout strongly suggests common driver routines parameterized by TPC instance.

Risks:
- Every queue family is multiply indexed, and all indices are flattened into macro names, so accidental off-by-one or copy/paste errors are easy.
- Security/property/error registers are present, but this file alone does not tell the caller what safe values are.
- Misspelled legacy names like `CHOISE` should be considered stable API tokens, not mistakes to fix.

Study notes:
- Best read as the TPC5 instantiation of a standard QMAN register template.
- Comparing against `tpc4_qm_regs.h` is useful for confirming which differences are real hardware variation versus just instance base relocation; in this prompt, the visible layout is effectively identical.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc6_cfg_regs.h`
Auto-generated raw register map for `TPC6_CFG`. Like TPC4/TPC5 CFG, it is a constant table for one accelerator instance.

Important symbols/configuration:
- Contains the same repeated tensor programming banks for kernel and QM contexts, with 16 tensor slots each and 5 dimensions per slot.
- Exposes the same higher-level control areas: sync object messaging, kernel base/TID/config/id, `SRF_0..31`, status/protection/semaphore/flags, TPC command/execute/stall, cache/rate limits, interrupts, LUT bases, debug memory, inflight counters, and MBIST registers.
- Base addresses start at `0xF86400`, continuing the +`0x400000` per-instance progression from TPC4 and TPC5.

Dependencies/integration role:
- Used by low-level Gaudi driver code to program TPC6 MMIO registers.
- Requires external knowledge for field encoding; this header is only address metadata.

Risks:
- Repetition and identical naming patterns across instances make cross-instance confusion a primary maintenance hazard.
- Hardware-facing typos in macro names must remain intact for source compatibility.
- No reset values, access widths, or side-effect semantics are visible.

Study notes:
- This header confirms a highly regular TPC CFG register template across instances 4, 5, and 6.
- Research effort is better spent on shared programming patterns than on per-instance differences, since only the address block shifts here.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc6_qm_regs.h`
Auto-generated `TPC6_QM` QMAN register map. It is the TPC6 instance of the same queue-manager layout seen for TPC4 and TPC5.

Important symbols/configuration:
- `GLBL_*` covers global configuration, protection, error handling, secure/non-secure properties, status, and message enables.
- `PQ_*` defines 4 producer queues; `CQ_*` defines 5 completion queues with pointers, sizes, control, and status.
- `CP_*` covers command-processor message buffers, LDMA offsets, fences, current instruction tracking, barriers, debug, and AXI user fields.
- `ARB_*` exposes arbitration configuration, credits, queue choice offsets, inflight limits, and error/status registers.
- Final registers manage CGM behavior, local range, read/write rate limiting, indirect APB gateway access, and global error address/data.

Dependencies/integration role:
- Supplies the instance-specific MMIO addresses for TPC6 queue submission/completion/arbitration logic.
- Likely paired with common queue-management code and separate field-definition headers.

Risks:
- No inline documentation exists for queue counts, valid bit values, or ordering rules.
- The presence of secure/non-secure and error-path registers implies correctness and privilege sensitivity that this file cannot validate.
- Instance layout sameness means incorrect header selection can silently target the wrong hardware window.

Study notes:
- Address base is `0xF88000`, preserving the +`0x400000` stride from TPC4/TPC5 QM.
- For ABI/tooling work, the key fact is stability of names and offsets; for behavior work, this header must be paired with code that interprets these registers.
