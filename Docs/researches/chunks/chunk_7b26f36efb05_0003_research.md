# Chunk Research: chunk_7b26f36efb05_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`
Line range: 4979-7454

## Scope

This chunk is a generated AMDGPU MMHUB 9.4.1 register-offset header slice. It contains only preprocessor constants: each visible register offset macro is paired with a `_BASE_IDX` macro, and every `_BASE_IDX` value in this range is `1`.

The line range starts in the middle of the `mmhub_dagb_dagbdec6` address block, covers complete blocks for `mmhub_dagb_dagbdec7`, `mmhub_ea_mmeadec5`, `mmhub_ea_mmeadec6`, `mmhub_ea_mmeadec7`, `mmhub_pctldec1`, and several instance-1 L1/L2 VM blocks, then ends in the middle of `mmhub_utcl2_vml2vcdec:1`. The visible numeric offset range is `0x30ab` through `0x3a9f`.

## APIs And Macros Defined

- `mmDAGB6_*` tail macros cover the end of DAGB6 read-client pending state, all DAGB6 write-client offsets, write control, GMI control, address/data DAGB burst and lazy timer controls, clock-gating controls, virtual-channel write controls, write credits, pending-state probes, FIFO status, perf counters, and reserved offsets from `0x30ab` to `0x30ff`.
- `mmDAGB7_*` defines a complete DAGB7 decoder block at base address `0x74400`, with read clients `RDCLI0` through `RDCLI15`, read control and pending status, write clients `WRCLI0` through `WRCLI15`, write control and pending status, DAGB delay/misc/FIFO/credit state, perf counters, and reserves from offsets `0x3100` through `0x317f`.
- `mmMMEA5_*`, `mmMMEA6_*`, and `mmMMEA7_*` define three complete MMEA decoder instances at base addresses `0x74a00`, `0x74f00`, and `0x75400`. Each instance includes DRAM/GMI/IO client-to-group maps, read/write group burst, lazy, CAM, priority, urgency, and quantization registers; address normalization and DRAM/GMI hole controls; address decoder bank/hash/harvest controls; address-decode register sets 0 through 2; SDP arbitration/priority/credit/tag reserve controls; latency/perf/EDC/DSM/error/misc controls; and `ADDRDEC_SELECT`.
- `mmPCTL1_*` defines the PCTL1 block at base address `0x76300`, including MMHUB deep-sleep and power-gating overrides, slice 0 through 4 DAGB busy/deep-sleep allow state, UTCL2 and slice misc controls, register-engine execute/index/data registers, and save/restore register range and exclusion-set offsets for UTCL2 plus slices 0 through 4.
- `mmVML1_1_*` defines L1 TLB status registers for TLB0 through TLB7 at base address `0x76500`.
- `mmVML1PL1_*` defines L1 perf-counter configuration and result-control offsets at base address `0x76580`.
- `mmVML1PR1_*` defines L1 perf-counter low/high result offsets at base address `0x765c0`.
- `mmATCL2_1_*` defines ATC L2 control/status/debug/perf-counter, fault, and group round-trip class offsets at base address `0x76600`.
- `mmVML2PF1_*` defines VML2 page-fault controls and status at base address `0x76700`, including retry-address, fault-address, default-page address, interrupt, page-fault count, walker debug, and clock-gating controls.
- `mmVML2VC1_*` begins the VML2 virtual-context block at base address `0x76800`. This chunk includes VM context control registers for contexts 0 through 15, context-disable state, invalidate engine sem/request/ack registers for engines 0 through 17, invalidate address ranges for engines 0 through 17, context page-table base addresses for contexts 0 through 15, and page-table start addresses for contexts 0 through 10 before the chunk ends.

## Control Flow

There is no runtime control flow in this chunk. The C preprocessor exposes constants to other AMDGPU driver sources and generated register access helpers.

The only visible structure is generated ordering by address block and ascending register offset. Consumers typically pass these `mm...` constants through AMDGPU register access macros such as `SOC15_REG_ENTRY`, `RREG32_SOC15`, `WREG32_SOC15`, or related helpers outside this header; those consumers determine any runtime sequencing, polling, or write ordering.

## State And Data Effects

This header does not allocate storage, emit code, or mutate state by itself. Its state effect is compile-time binding of symbolic register names to MMHUB 9.4.1 offset values and base-index selectors.

The constants are hardware-facing. Incorrect values would redirect reads or writes to the wrong MMHUB registers. In this chunk, that risk spans high-impact state such as DAGB client arbitration, MMEA address decoding, PCTL deep-sleep/register-save controls, ATC/VML1/VML2 status, page-fault handling, TLB invalidation, and VM context page-table base/start addresses.

## Dependencies

- The file-level include guard and license header are defined before this chunk.
- Register fields, masks, shifts, and reset defaults are not defined here. Related generated files such as `mmhub_9_4_1_sh_mask.h` and `mmhub_9_4_1_default.h` are needed to interpret bit layout and default values for these offsets.
- AMDGPU register access code depends on these names having the expected `mm` prefix and matching `_BASE_IDX` partners. Local searches show direct users of the MMEA5/6/7 EDC and error-status offsets in `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c`, via `SOC15_REG_ENTRY(MMHUB, 0, mmMMEA*_...)`.
- The `_BASE_IDX` value `1` is meaningful to the SOC15/MMIO register address translation layer outside this file. This chunk assumes the caller combines the offset and base index using the AMDGPU register framework rather than treating the offset as a raw byte address.
- The address-block comments give byte-like block bases, while the macro values are register offsets in the generated AMD register namespace. The relationship between block base comments and macro offsets is resolved by generated tooling and SOC15 address translation outside this chunk.

## Risks And Invariants

- The chunk begins mid-block: line 4979 is `mmDAGB6_RDCLI_OARB_PENDING_BASE_IDX`, whose matching offset macro is in the previous chunk. Any per-file merger must reconcile this orphaned `_BASE_IDX` with the preceding line range.
- The chunk ends mid-block at `mmVML2VC1_VM_CONTEXT10_PAGE_TABLE_START_ADDR_LO32`; the matching `_BASE_IDX`, context 10 high word, remaining contexts, end-address registers, and later VML2VC1 state continue in the next chunk.
- The header is generated and highly repetitive. Manual edits are risky because register names, offsets, and `_BASE_IDX` pairs must stay aligned exactly.
- Most offset macros advance monotonically in visible register order, but there are intentional gaps and reserved ranges. Consumers should not infer contiguous valid hardware state from numeric continuity alone.
- `MMEA5`, `MMEA6`, and `MMEA7` are structurally parallel. Divergence between instances may be hardware-defined, but accidental drift would be easy to miss in review because of the repeated macro pattern.
- `PCTL1` names encode UTCL2 and slice-specific register-save ranges. Incorrect offsets here could affect suspend/resume or power-management save/restore behavior rather than immediately failing at compile time.
- `VML2VC1` exposes many context and invalidate-engine registers by ordinal. Off-by-one errors would likely compile cleanly but target the wrong VM context or invalidate engine.

## Unresolved Cross-Chunk References

- The earlier part of `mmhub_dagb_dagbdec6`, including `mmDAGB6_RDCLI_OARB_PENDING`, is in the previous chunk.
- The continuation of `mmhub_utcl2_vml2vcdec:1`, including the `_BASE_IDX` partner for the final visible macro and later VML2VC1 page-table start/end and related VM registers, is in the next chunk.
- File-level consumers that configure MMHUB 9.4.1 VM contexts, TLB invalidation, PCTL power states, and DAGB/MMEA routing are outside this line range.
- Bitfield semantics for every offset in this chunk require the corresponding shift/mask header; reset/default semantics require the corresponding default header.
- Hardware-generation provenance for the address-block layout is not visible in this repository slice; the chunk should be treated as generated register metadata rather than hand-authored driver logic.
