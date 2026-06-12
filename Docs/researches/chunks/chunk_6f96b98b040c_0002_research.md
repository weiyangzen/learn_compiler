# Chunk Research: chunk_6f96b98b040c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_sh_mask.h`
Line range: 2605-4535

## Scope

This chunk is the tail half of a generated AMD VCN 2.6.0 register shift/mask header. It contains 1,673 `#define` constants: 836 `__SHIFT` macros, 838 `_MASK` macros, and the closing include guard at line 4535. There are no functions, structs, enums, executable statements, or direct MMIO accesses in this range.

The chunk starts mid-register at the remaining `UVD_JRBC_IB_BUF_STATUS` masks from the prior address block, then covers the full `uvd0_uvd_jrbc_enc_dec`, `uvd0_uvd_mpcdec`, `uvd0_uvd_pg_dec`, and `uvd0_uvd_rbcdec` blocks. It then covers most or all of the `uvd0_uvddec` block through UVD status, reset, clock/power gating, VCPU/SUVD/system interrupt fields, ring-buffer programming, context/mailbox registers, MPEG2 helper registers, version, and general-purpose scratch registers.

## APIs And Data Defined

- The exported API surface is preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` values define field least-significant bit positions; `_MASK` values define already-positioned 32-bit masks with `L` suffixes.
- These constants are field metadata only. Register offsets are expected from the paired generated offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_offset.h`.
- The visible JRBC decode tail defines indirect-buffer status, size-update, conditional-read timer, reference data, JPEG preempt command/fence data, ring-buffer size, and scratch-field constants.
- `uvd0_uvd_jrbc_enc_dec` mirrors the JPEG ring-buffer/indirect-buffer command interface for encode-side JPEG work: write/read pointers, fetch control, urgent priority, ref data, conditional-read timers, soft reset/status bits, buffer status, preempt command, fence data, ring size, and scratch state.
- `uvd0_uvd_mpcdec` defines motion/picture controller fields for memory-controller swap selection across reference surfaces, luma/chroma search and hit counters, controller reset/perf/test/urgent bits, pitch, mux/ALU set selection, performance counters, and indirect index/data access.
- `uvd0_uvd_pg_dec` defines power-gating and dynamic-power-gating control/status fields: per-subblock PG FSM config/status, UVD/JPEG power status, harvesting disables, DPG LMA control/data/mask, pause request/ack bits, scratch registers, VCPU cache BAR/VMID metadata, page-fault status/clear bits, firmware version, DPG clock report, GFX address-config fields, general counters, deep-sleep controls, RAS poisoned-status bits, and RAS interrupt arbitration.
- `uvd0_uvd_rbcdec` defines ring-buffer controller command fields: IB size and remaining size, RB control, read/write pointers, VCPU access, firmware semaphore command/status/timeouts, urgent control, write-pointer polling, semaphore address fields, engine start controls, job start, buffer status, and byte-swap controls.
- `uvd0_uvddec` defines top-level decode/codec state: busy/status fields, encode-pipe busy bits, firmware power status, UVD control and reset fields, clock-gating gate/status/control fields for core and sub-UVD blocks, GPCOM mailboxes, VCPU/SUVD/encoder/system interrupt enable/status/ack/route fields, master interrupt enable, job/context identifiers, ring-buffer base/size/read/write pointers for multiple rings, output-ring pointers, IOV mailbox fields, RB arbitration, context indirect access, CXW interrupt IDs, MPEG2/DXVA helper fields, clock-switch handshake, version fields, and `UVD_GP_SCRATCH0` through `UVD_GP_SCRATCH23`.

## Control Flow

There is no runtime control flow in this chunk. The ordering is generated data grouped by `// addressBlock:` comments and per-register comments.

Consumer control flow is indirect:

1. AMDGPU VCN code includes the matching VCN register offset and shift/mask headers for an ASIC generation.
2. Driver code selects the relevant VCN IP version and programs registers through `RREG32`, `WREG32`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, or related helper macros.
3. The constants in this chunk are ORed, cleared, shifted, or used as masks when composing register values for reset, ring setup, clock/power gating, interrupts, firmware messaging, semaphore operations, and status polling.
4. Hardware state changes only when a consumer writes a register named by the paired offset macro; this header by itself only supplies bit positions.

Repository searches show nearby VCN/UVD generations consuming same-named masks in `sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v6_0.c`, especially for `UVD_CGC_GATE`, `UVD_SUVD_CGC_GATE`, and `UVD_SOFT_RESET`. This exact `vcn_2_6_0` header had no direct textual includer visible in the searched tree slice, so it may be generated for table completeness or referenced through build/config paths not visible by simple include-name search.

## State And Data Effects

- The header owns no mutable state.
- Consuming code uses these constants to mutate VCN hardware state: command/ring pointers, indirect-buffer fetch controls, JPEG preemption/fence registers, MPC counters and muxing, DPG and PG FSM controls, page-fault status/clear bits, RAS status/ack bits, firmware semaphore state, engine start state, reset lines, clock-gating modes, interrupt enables/acks, firmware/driver messages, context IDs, and scratch registers.
- Several groups are paired enable/status/ack triplets with matching bit layouts: `UVD_VCPU_INT_EN`, `UVD_VCPU_INT_STATUS`, `UVD_VCPU_INT_ACK`; `UVD_SUVD_INT_EN`, `UVD_SUVD_INT_STATUS`, `UVD_SUVD_INT_ACK`; and `UVD_SYS_INT_EN`, `UVD_SYS_INT_STATUS`, `UVD_SYS_INT_ACK`.
- Reset and clock-gating state is split across broad registers: `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_CGC_GATE`, `UVD_CGC_STATUS`, `UVD_CGC_CTRL`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_GATE`, `UVD_SUVD_CGC_STATUS`, and `UVD_SUVD_CGC_CTRL`.
- Ring state is represented both in JRBC/RBC-specific command blocks and in top-level ring-buffer base/size/read/write pointer sets for `UVD_RB_*`, `UVD_RB_*2`, `UVD_RB_*3`, `UVD_RB_*4`, and `UVD_OUT_RB_*`.
- Full-width `0xFFFFFFFFL` masks are common for payload, data, base-high, scratch, mailbox, context, and dummy fields. They are intentional register-field declarations, not local unbounded arithmetic.

## Dependencies

- The matching offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_2_6_0_offset.h` supplies register addresses. This chunk cannot program hardware without those offsets.
- Consumers depend on AMDGPU register-access helpers and SOC/IP mapping infrastructure to bind these generated names to actual VCN MMIO addresses.
- Field names overlap heavily with older UVD/VCN generations; same-named masks are used by VCN/UVD driver code for clock gating, reset, and interrupt programming. Correctness depends on building the intended ASIC-generation header set, not mixing shift/mask constants from another generation.
- Hardware semantics come from AMD's generated ASIC register database. Legal encodings, reset values, write-one-to-clear behavior, and status side effects are not encoded in this header.
- The include guard opened before this chunk and closes at line 4535. Any merge must preserve that guard relationship with earlier chunks.

## Risks And Invariants

- Numeric fidelity is the dominant invariant. A wrong shift or mask silently compiles while causing register writes to hit the wrong hardware bit.
- Shift/mask pairing must stay exact by register and field name. This chunk begins after the register comment and first shift for `UVD_JRBC_IB_BUF_STATUS`, so validation must include the preceding chunk.
- Several fields are clear/ack/status fields. Incorrect masks can leave stale page-fault, semaphore, RAS, VCPU, SUVD, or system-interrupt status pending, or accidentally clear neighboring status bits.
- Reset and clock-gating fields are high impact. Bad masks in `UVD_SOFT_RESET*`, `UVD_CGC_*`, or `UVD_SUVD_CGC_*` can leave subblocks held in reset, clocked off, or falsely reported active/inactive.
- Ring-buffer address and pointer masks enforce alignment, often shifting bases by 6 bits and pointers/sizes by 4 bits. Misusing full addresses without respecting these masks can corrupt ring setup.
- Repeated ring sets and repeated interrupt enable/status/ack groups invite copy/paste or generation drift. Consumers must use the register instance matching the ring or interrupt domain they intend to touch.
- Some repository code for neighboring generations references masks absent from this visible VCN 2.6.0 slice, such as `UVD_CGC_GATE__SCPU_MASK`; that is a cross-generation mismatch risk if common code assumes fields exist for every generated header.
- Manual edits are risky because this file is generated hardware ABI data. Regeneration from the ASIC database and comparison against offsets/specification is safer than hand patching.

## Unresolved Cross-Chunk References

- Lines before 2605 contain the file header, include guard opening, earlier address blocks, and the missing start of `UVD_JRBC_IB_BUF_STATUS`, including its register comment and `IB_BUF_VALID` shift.
- The paired offset definitions for every register in this chunk are outside this file in `vcn_2_6_0_offset.h`; this chunk cannot verify that every field group has a matching address macro.
- Runtime consumers for VCN 2.6.0 were not found by a direct include-name search. Cross-file research is needed to decide whether this generated header is actively used, indirectly included, or retained for completeness.
- Field encodings, reset defaults, access type, and write-one-to-clear behavior are not visible in the generated shift/mask header and require ASIC register documentation or generator metadata.
- This chunk ends with `#endif`, so there are no later in-file chunks for this source after line 4535; whole-file synthesis still needs earlier chunks to summarize complete file coverage.
