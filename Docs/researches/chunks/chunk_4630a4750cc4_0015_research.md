# Chunk Research: chunk_4630a4750cc4_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 35050-37460

## Scope

This chunk is a generated AMD GC 10.3.0 register shift/mask header slice. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks for graphics clock-gating, graphics hypervisor decode, RLC virtualization, and SDMA0/SDMA1 virtualization/public register groups. There are no functions, structs, enums, variables, includes, executable statements, or direct MMIO offsets in this range.

The requested range starts in the tail of `CGTT_SC_CLK_CTRL1`, after its shift definitions and first masks have already appeared in the previous chunk. It ends inside `SDMA1_PUB_REG_TYPE1`, before the remaining mask definitions for that register and later SDMA1 public register groups. Within the requested lines there are 2,172 `#define` entries, but the boundary cuts mean this is not a clean set of shift/mask pairs.

## APIs And Register Contracts

The exported API is the macro namespace consumed by AMDGPU register helpers:

- `...__SHIFT` gives the least-significant bit position for a hardware field.
- `..._MASK` gives the raw 32-bit field mask, usually with an `L` suffix.
- Prefixes encode the hardware block or instance, including `CGTT_`, `SQ_`, `CP_`, `GRBM_`, `RLC_`, `SDMA0_`, and `SDMA1_`.

Major visible register groups:

- Clock-gating and clock-control macros for shader/graphics blocks: `CGTT_SC_CLK_CTRL1/2`, `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, `CGTT_SX_CLK_CTRL0-4`, `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCPI_CLK_CTRL`, `CGTT_GDS_CLK_CTRL`, `DB_CGTT_CLK_CTRL_0`, `CB_CGTT_SCLK_CTRL`, `GL2C_CGTT_SCLK_CTRL`, `GL2A_CGTT_SCLK_CTRL`, `GL2A_CGTT_SCLK_CTRL_1`, `CGTT_CP/CPF/CPC/RLC_CLK_CTRL`, `RMI_CGTT_SCLK_CTRL`, `CGTT_TCPF_CLK_CTRL`, `GCR_CGTT_SCLK_CTRL`, `UTCL1_CGTT_CLK_CTRL`, `GCEA_CGTT_CLK_CTRL`, `SE_CAC_CGTT_CLK_CTRL`, `GC_CAC_CGTT_CLK_CTRL`, `GRBM_CGTT_CLK_CNTL`, `GUS_CGTT_CLK_CTRL`, and `CGTT_PH_CLK_CTRL0-3`.
- `gc_hypdec` command processor and graphics management registers: CP microcode address/data windows for PFP, ME, CE, MEC1, and MEC2; ME RAM read/write/data windows; instruction-cache base/control/operation fields for PFP, ME, CE, CPC, and MES; MES instruction/data/local aperture and bound registers; pipe priority; GRBM indexed save/restore selectors and data; CAM remap registers; interrupt-cookie pointer; and shader-engine remap controls.
- RLC virtualization and hypervisor registers: GPU IOV VF enable/config/status registers, SDMA status mirrors, RLCV timer interrupt/control/status fields, VF doorbell status/set/clear, VF masks, hypervisor semaphores, RLC clock controls, PACE timer/status/interrupt fields, IOV scheduler command/status fields, active function identifiers, interrupt status/disable/force fields, firmware checksums, F32 control/reset, SMU/RLC response registers, virtual reset request fields, reset vector bits, bootload size/address, RLC GPM/PACE/IOV/SRM memory windows, scratch/data windows, GTS offset fields, and per-SDMA IOV status/busy mirrors.
- `gc_sdma0_sdma0hypdec` SDMA0 virtualization/public registers: ucode address/data, VM context base/control, active function ID, virtual reset request, VF enable, context-register bitmap groups type0-type3, public-register bitmap groups type0-type3, VM control, and broadcast ucode address/data.
- `gc_sdma1_sdma1hypdec` SDMA1 virtualization/public registers: the same initial virtualization layout as SDMA0 through `SDMA1_PUB_REG_TYPE1`, with the chunk ending before the complete `SDMA1_PUB_REG_TYPE1` mask list.

## Control Flow

There is no local runtime control flow. The file order follows generated hardware metadata order:

1. Finish the visible tail of graphics clock-gating masks from the preceding `CGTT_SC_CLK_CTRL1` definition.
2. Define many GC clock-gating control registers with common `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, and `SOFT_OVERRIDE*` field layouts, plus block-specific overrides such as `MGLS_OVERRIDE`, `PERFMON`, `REG`, `DYN`, read/write/return, DRAM, and PH/SC/SQ/SX-specific clock overrides.
3. Enter the `gc_hypdec` address block and define CP, MES, GRBM, RLC, and GPU IOV virtualization field layouts.
4. Enter `gc_sdma0_sdma0hypdec` and define SDMA0 ucode, VM, reset, VF, context register, and public register bitmap layouts.
5. Enter `gc_sdma1_sdma1hypdec` and define the analogous SDMA1 layouts until the chunk stops partway through `SDMA1_PUB_REG_TYPE1`.

Runtime sequencing is external. Driver code includes this header, combines these field masks with companion register address macros, reads or writes MMIO registers, and applies hardware-specific ordering, polling, and acknowledgement semantics that are not represented here.

## State And Data Effects

This chunk allocates no storage and mutates no software state. It describes stateful hardware fields that downstream code may access:

- Clock-gating state for GC front-end, shader, texture/cache, command processor, RLC, GRBM, UTCL1, GCEA/GUS, PH, DB/CB/GL2, TD/TA, and related blocks. Fields include delay/hysteresis tuning and soft stall/force override bits that can keep sub-block clocks running or bypass normal gating.
- Shader/WGP force-on state via `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, and `SQ_LDS_CLK_CTRL`, split into SA0 and SA1 bit ranges.
- CP and MES firmware/program-memory state via ucode address/data registers, ME RAM address/data windows, instruction cache base address, VMID, execute-disable, cache policy, invalidation, and prime/complete status fields.
- GRBM and shader-engine selection state via save/restore index/data selectors, queue/VM/pipe fields, CAM address/remap data, and per-SE remap enable/remap fields.
- RLC/GPU IOV virtualization state for enabled VFs, active function IDs, VF/PF doorbell status, scheduler command execution and status, VM busy status, interrupt forcing/disabling, reset requests, SMU/RLC responses, RLCV and PACE timer status, semaphores, and per-SDMA status/busy mirrors.
- RLC firmware and memory window state for bootload addresses, ucode address/data windows, IRAM/SRM/scratch address/data windows, checksums, and GTS offsets.
- SDMA0/SDMA1 state for ucode loading, VM context base/control, active VF/PF identity, virtual reset requests, VF enablement, context register-group bitmaps, public register-group bitmaps, UTCL1-related public registers, atomic/preop fields, power/clock/control fields, and performance counter selector/result fields.

Some visible fields are command, sticky status, or handshake bits rather than passive configuration. Names such as `CMD_EXECUTE`, `CMD_STATUS`, `INT_CLEAR`, `FORCE_INT`, `RESET`, `VIRT_RESET_REQ`, `DOORBELL_STATUS_SET`, `DOORBELL_STATUS_CLR`, `INVALIDATE_CACHE`, `INVALIDATE_CACHE_COMPLETE`, `PRIME_ICACHE`, `ICACHE_PRIMED`, `EDC_COUNTER_CLEAR`, and `F32_RESET` imply side effects or ordering requirements supplied by hardware documentation and runtime driver code.

## Dependencies

- This slice depends only on the C preprocessor and the surrounding generated header context.
- The macros must be paired with companion GC 10.3.0 register offset/base-index definitions, likely from the matching generated `gc_10_3_0_d.h` style header. This file gives bit layouts but no register addresses.
- Consumers are AMDGPU low-level register helpers and direct MMIO code paths that pack, extract, set, clear, poll, or compare register fields using the `SHIFT` and `MASK` constants.
- Semantic correctness depends on AMD GC 10.3.0 register metadata. Reset values, access permissions, legal enum values, reserved-bit handling, write-one-to-clear behavior, and required programming sequences are outside this chunk.
- SDMA0 and SDMA1 groups depend on prefix consistency. Their virtualization/public register bitmap fields are parallel by name and bit position in this chunk, so usage sites likely expect instance-substitution symmetry.
- The clock-gating groups depend on hardware block-specific interpretation of generic-looking fields. Repeated `SOFT_STALL_OVERRIDE*` and `SOFT_OVERRIDE*` names do not identify the internal clock domain without the register name and ASIC documentation.

## Risks And Invariants

- Boundary risk: the chunk starts inside `CGTT_SC_CLK_CTRL1` masks and ends inside `SDMA1_PUB_REG_TYPE1`; neither boundary register is self-contained in this report range.
- Every `SHIFT` and `MASK` pair must agree on offset and width. A wrong constant compiles cleanly but can corrupt adjacent hardware fields during read-modify-write operations.
- Reserved and spare fields are explicitly named and masked in many registers. Runtime code should preserve reserved bits unless the hardware programming guide says otherwise.
- High-bit masks such as `0x80000000L`, `0xFFFF0000L`, `0xFFFFFFFEL`, `0xFFF80000L`, and `0xFFFFFFFFL` require unsigned 32-bit handling in callers and tooling. Signed arithmetic or narrow integer assumptions can misinterpret these values.
- Clock-gating override fields can materially affect power, performance, hangs, and debug behavior. Treating soft override bits as ordinary feature flags can leave clocks forced on or unexpectedly gated.
- Command/status fields can be edge-sensitive or sticky. Blind read-modify-write on registers containing clear, reset, execute, invalidate, or force bits may trigger commands or clear events unintentionally.
- SDMA context/public register type macros are bitmaps of register groups, not the underlying SDMA register fields themselves. Consumers must not confuse a `SDMA0_PUB_REG_TYPE*__SDMA0_*_MASK` bit with the mask for that named target register.
- Manual edits are high risk because this appears generated and feeds low-level GPU initialization, power, virtualization, firmware loading, and scheduler control paths.

## Unresolved Cross-Chunk References

- The previous chunk contains the beginning of `CGTT_SC_CLK_CTRL1`, including its comment marker and shift definitions before the first visible line in this range.
- The following chunk contains the rest of `SDMA1_PUB_REG_TYPE1`, plus later SDMA1 public register groups such as `SDMA1_PUB_REG_TYPE2/3` and any registers after them.
- Register offsets, base-index macros, address-block base definitions, and include guards are outside this line range.
- Runtime usage sites are outside this header. They are required to determine which fields participate in normal clock-gating setup, CP/RLC firmware loading, SR-IOV scheduling, VF/PF reset, SDMA context save/restore, and SDMA public register virtualization.
- Hardware metadata is outside the chunk; valid values, reset defaults, access modes, reserved-bit write rules, and side-effect semantics remain unresolved.
