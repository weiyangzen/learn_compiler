## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_regs.h`
Purpose: top-level Gaudi ASIC register umbrella header. It aggregates many block-specific auto-generated register and mask headers, then adds a smaller set of hand-maintained convenience macros for cross-block addresses and status/control offsets.

Important symbols/configuration:
- Includes register maps for major Gaudi blocks: PSOC, CPU IF, MMU/STLB, DMA0-7 QM/core, MME0-3 control/QM, TPC0-7 config/QM, DMA IF, NIF/SIF routers, NIC QM blocks.
- Includes selected mask headers only for representative blocks (`dma0_*`, `mme0_qm_masks.h`, `tpc0_*`, `psoc_global_conf_masks.h`), suggesting reuse of shared bit layouts across identical block instances.
- Defines common ECC offsets and clear bits:
  - `GAUDI_ECC_*_OFFSET`
  - `GAUDI_ECC_MEM_INFO_CLR_SERR_MASK`, `..._DERR_MASK`
- Defines standalone MMIO addresses for sync managers, SIF/NIF LBW protection registers, DMA IF weights, MME SBAB/ACC signals, PCIe/PLL/PSOC/GIC registers.

Dependencies:
- Directly depends on all included per-block headers.
- Uses `BIT(8)`/`BIT(9)` without defining `BIT`; this relies on an upstream/transitive kernel macro include.

Integration role:
- Acts as the canonical include for driver code that needs broad Gaudi register visibility without pulling each block header individually.
- The hand-authored macros bridge gaps not covered by the generated per-block headers, especially fabric/router, ECC, PCIe, and PLL-related addresses.

Risks:
- Mixed provenance: most content is generated indirectly via includes, but the local defines are manual and can drift from hardware specs.
- Sparse mask coverage at this level may hide an assumption that block instances are layout-identical.
- Address-only macros provide no typing or field semantics; misuse is easy.

Study notes:
- Treat this file as the Gaudi register index, not the semantic source of truth.
- Repeated address families show Gaudi’s replicated topology: 8 SIF/NIF routers, 4 MME blocks, 4 sync managers, multiple DMA IF quadrants.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme0_ctrl_regs.h`
Purpose: auto-generated register address map for the `MME0_CTRL` block, exposing MMIO offsets for descriptor programming, execution control, status, interrupts, and shadow descriptor banks.

Important symbols/configuration:
- `ARCH_*` region (`0x60000+`) describes the active descriptor layout:
  - base addresses for S/L/O tensors
  - tensor valid elements, loop strides, ROI sizes, spatial strides/sizes
  - AGU local/remote ROI base and start offsets
  - sync object, perf event, padding, metadata, rate-limiter fields
- Runtime control/status:
  - `mmMME0_CTRL_CMD`, `STATUS1`, `RESET`, `QM_STALL`, `INTR_CAUSE`, `INTR_MASK`, `PROT`
  - PCU/rate-limiter controls and debug counters
- Four shadow banks (`SHADOW_0` .. `SHADOW_3`) duplicate the descriptor register layout at later offsets, likely for staged/preloaded work descriptors.

Dependencies:
- Standalone macro header; consumed by higher-level Gaudi driver code and by aggregate headers like `gaudi_regs.h`.

Integration role:
- Defines the software-visible ABI for programming MME0 workloads via MMIO.
- Shadow banks imply command buffering or descriptor preloading support around the MME execution pipeline.

Risks:
- Pure offsets only: field meanings, units, and valid combinations are not encoded here.
- Very large duplicated surface area increases the chance of using the wrong tensor/AGU/shadow register.
- Auto-generated warning means manual edits are unsafe and will be overwritten.

Study notes:
- The naming scheme is the main guide: `TENSOR_{S,L,O}`, `AGU_{S,L,O}_{LOCAL,REMOTE}`, then descriptor-global control.
- The shadow-bank replication is the dominant structural feature; learn one bank, then map the same pattern across `SHADOW_0..3`.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme0_qm_masks.h`
Purpose: auto-generated bitfield definitions for the `MME0_QM` queue manager registers. It provides `*_SHIFT`/`*_MASK` pairs for global config, queues, completion queues, command processor, arbiter, clock gating, rate limiting, and error reporting.

Important symbols/configuration:
- Global enable/stop/flush and protection:
  - `MME0_QM_GLBL_CFG0/1_*`
  - `MME0_QM_GLBL_PROT_*`
  - `MME0_QM_GLBL_ERR_CFG_*`
- Security properties:
  - `...SECURE_PROPS_*_ASID/MMBP`
  - `...NON_SECURE_PROPS_*_ASID/MMBP`
- Queue programming:
  - PQ/CQ base, size, PI/CI, credits, inflight counts, empty/busy bits
- CP/control-path state:
  - fence counters/data, message bases, current instruction, barrier config, debug, stop/fence-progress/error bits
- Arbiter:
  - master/slave enable, credits, WRR weights, choice watchdog/fullness, error cause/message enable
- Power/perf:
  - `CGM_*`, local-range, strict priority, read/write rate-limiter, AXCACHE, indirect gateway APB status.

Dependencies:
- Paired with `mme0_qm_regs.h`; masks are meaningful only when applied to the corresponding register offsets.

Integration role:
- Supplies the field-level ABI needed for read-modify-write of the MME0 queue manager.
- Enables driver code to configure queue topology, security tags, arbitration, and error handling without magic bit constants.

Risks:
- Some register families exist in `_0.._4` forms, but several mask blocks are generic or named after a single representative register; callers must map them to the correct indexed offset.
- Field names expose hardware concepts but not legal value ranges beyond mask width.
- Any mismatch with the paired `*_regs.h` generation would be hard to detect at compile time.

Study notes:
- Read this alongside `mme0_qm_regs.h`: offsets answer “where”, masks answer “which bits”.
- The block structure is hierarchical: global config -> PQ/CQ rings -> CP -> arbiter -> CGM/rate-limit/debug.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme0_qm_regs.h`
Purpose: auto-generated MMIO offset map for the `MME0_QM` queue manager block.

Important symbols/configuration:
- Global region starts at `0x68000`:
  - `GLBL_CFG0/1`, `GLBL_PROT`, `GLBL_ERR_CFG`, security/non-secure props, status, message enables
- Producer queues:
  - four PQ instances with base/size/PI/CI/config/status/user fields
- Completion queues:
  - five CQ instances with config/status/pointer/size/control/FIFO count fields
- Command processor:
  - per-CQ message base registers, LDMA offsets, fence data/counters, CP status/current instruction/barrier/debug/user fields
- Arbiter block around `0x68A00`:
  - config, WRR weights, master credits, choice offsets, slave/master linkage, error/status registers
- CGM/range/rate-limit/debug tail:
  - `CGM_*`, `LOCAL_RANGE_*`, strict-priority, HBW/LBW rate limiting, indirect APB gateway, global error address/data, mem-init-busy.

Dependencies:
- Intended to pair with `mme0_qm_masks.h` for bitfield access.
- Included transitively by `gaudi_regs.h`.

Integration role:
- Defines the address layout for the MME0 work-submission and completion infrastructure.
- Bridges higher-level driver queue abstractions to physical MMIO programming.

Risks:
- Heavy index-based repetition (`_0.._4`, `_0.._31`) makes off-by-one and wrong-instance bugs plausible.
- The file encodes no stride abstractions; users must know which queues/register families are 4-way, 5-way, or 32-way.
- As generated source, local fixes should not be applied here.

Study notes:
- PQ count appears to be 4; CQ count appears to be 5; arbiter master-credit arrays run to 32.
- The address ranges segment cleanly by function, so grouping accesses by block region is a practical way to understand driver code.

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme1_ctrl_regs.h`
Purpose: auto-generated register address map for `MME1_CTRL`, structurally parallel to `MME0_CTRL` but based at the MME1 address window (`0xE0000+`).

Important symbols/configuration:
- Same descriptor-programming families as `MME0_CTRL`:
  - `ARCH_*` tensor/base/AGU/descriptor registers
  - runtime control/status/interrupt/protection/PCU/debug registers
  - replicated `SHADOW_0..3` banks
- Base offsets differ from MME0, but the naming and ordering are effectively mirrored.

Dependencies:
- Standalone macro header consumed by Gaudi driver code, and aggregated by `gaudi_regs.h`.

Integration role:
- Provides per-instance MMIO offsets for the second MME engine.
- The strong one-to-one naming parity with `MME0_CTRL` supports shared driver logic parameterized by base/block identity.

Risks:
- Because this file closely mirrors `MME0_CTRL`, copy/paste bugs across instances are a real maintenance hazard in consumers.
- No semantic distinction is encoded beyond the `MME1` prefix and base address.
- Auto-generated status means edits belong in the generator/spec source, not here.

Study notes:
- Best read as “MME0 control map shifted to a new base.” Comparing `MME0_CTRL` and `MME1_CTRL` is useful to confirm which fields are instance-invariant versus instance-local.
- The duplicated shadow-bank structure suggests identical execution programming semantics across MME instances.
