# Chunk Research: chunk_991ea751badf_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`  
Line range: 5028-7372

## Scope

This chunk is a middle slice of the generated GC 11.5.0 register shift/mask header. It is data-only C preprocessor content: it defines `__SHIFT` bit positions and `_MASK` bit masks for GPU graphics-core registers, with no functions, structs, enums, or executable statements.

The range begins inside the mask half of `DB_DEBUG`, continues through depth-buffer, render-backend, graphics-broadcast, color-buffer, GCEA arbitration, SPI throttling, and RMI register fields, then ends inside the `RMI_UTCL1_CNTL1` shift definitions. It contains 2,191 `#define` lines in the requested slice, including 1,096 visible shift definitions and 1,170 visible mask definitions; the mismatch is expected because the chunk starts and ends mid-register.

## APIs And Data Defined

The exposed API is a collection of preprocessor constants named in the generated form:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask, usually as a 32-bit hexadecimal constant with an `L` suffix.

Major visible register families are:

- Depth-buffer debug and flow-control fields: `DB_DEBUG`, `DB_DEBUG2`, `DB_DEBUG3`, `DB_DEBUG4`, `DB_DEBUG5`, `DB_DEBUG6`, `DB_DEBUG7`, stutter controls, credit limits, watermarks, subtile controls, cacheline/free FIFO depths, burst configuration, ring control, memory-arbiter watermarks, exception controls, and fine-grain clock-gating controls.
- Render-backend and global graphics fields: `CC_RB_REDUNDANCY`, `CC_RB_BACKEND_DISABLE`, `CC_RB_DAISY_CHAIN`, `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, `GB_BACKEND_MAP`, and `GB_GPU_ID`.
- Color-buffer controls: `CB_KEY_OVERRIDE_0` through `CB_KEY_OVERRIDE_7`, `CB_HW_CONTROL`, `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, `CB_HW_CONTROL_3`, `CB_HW_CONTROL_4`, `CB_DCC_CONFIG`, `CB_DCC_CONFIG2`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, `CB_FGCG_SRAM_OVERRIDE`, `CHICKEN_BITS`, and `CB_CACHE_EVICT_POINTS`.
- `gc_gceadec`, `gc_gceadec2`, and `gc_gceadec3` GCEA fields for DRAM and IO client-to-group maps, group-to-VC maps, lazy mode, CAM control, page/group burst behavior, read/write priority age, queuing, fixed priority, urgency, urgency masking, priority quanta, SDP arbitration, SDP priority, credits, tag/VCC/VCD reserves, request control, miscellaneous flags, latency sampling, MAM controls, EDC counters, GL2C XBR burst limits, probe control/map, error status, return-memory reserve, and SDP enable.
- `gc_spipdec2` SPI fields for `SPI_PQEV_CTRL` and `SPI_EXP_THROTTLE_CTRL`, covering PQ event timing, export throttle period/step/stall thresholds, skew count, enable, and reset.
- `gc_rmi_rmidec` RMI fields for general control, early write-ack and policy overrides, combined error/status flags, FIFO occupancy/free-space probes, crossbar configuration, probe-pop logic, UTC XNACK/permission controls, demux arbitration, and the visible beginning of UTCL1 control.

Several fields are multi-bit packed values rather than booleans, such as `GB_ADDR_CONFIG__PIPE_INTERLEAVE_SIZE`, `GB_ADDR_CONFIG__NUM_SHADER_ENGINES`, `DB_DEBUG2__CLK_OFF_DELAY`, `GCEA_*_PRI_*`, `GCEA_*_CLI2GRP_MAP*`, `GCEA_IO_*_URGENCY_MASKING`, `SPI_EXP_THROTTLE_CTRL__EXP_STALL_THRESHOLD`, `RMI_GENERAL_CNTL__VMID_BYPASS_ENABLE`, and `RMI_UTCL1_CNTL1__CLIENTID`.

## Control Flow

There is no runtime control flow in this chunk. These macros affect control flow indirectly through consumers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `SOC15_REG_GOLDEN_VALUE`, `IMU_RLC_RAM_GOLDEN_VALUE`, `RREG32_SOC15`, and `WREG32_SOC15` call sites.

Typical use is:

1. A GC 11.5.0 implementation includes `gc_11_5_0_offset.h` and this matching shift/mask header.
2. A symbolic register name and field name are passed to generated helper macros.
3. The helper token-pastes the register and field into `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
4. Reads are masked and shifted into host values, or host values are shifted and masked before being written back to MMIO registers.

Because token pasting is the API contract, exact macro spelling is part of behavior. A field rename can break compilation; a numeric shift or mask error can compile cleanly while programming or decoding the wrong hardware bits.

## State And Data Effects

This header has no mutable state and performs no hardware access by itself. Its constants define how other code interprets or updates mutable GPU register state.

The state domains visible in this chunk include:

- DB depth/stencil debug, cache, FIFO, burst, exception, stutter, synchronization, and clock-gating state.
- RB/GB topology and addressing state, including backend disable/redundancy, backend mapping, GPU ID, pipe interleave, packer count, pipe count, shader engine count, render-backend-per-SE count, and compressed-fragment settings.
- CB behavior for DCC, key overrides, memory arbitration, cache eviction, and hardware-control workarounds.
- GCEA memory and IO arbitration state, including client routing, virtual-channel mapping, priority scheduling, urgency masking, reserve pools, credits, probe selection, EDC counters, latency sampling, and error reporting.
- SPI export throttling state.
- RMI routing, FIFO, crossbar, UTC/XNACK, demux, and UTCL1 invalidation/control state.

The masks and shifts must agree with the corresponding register offsets in `gc_11_5_0_offset.h`; this chunk only defines field layout, not register addresses.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c` directly includes `gc/gc_11_5_0_sh_mask.h` together with `gc/gc_11_5_0_offset.h`.
- Register helpers such as `REG_GET_FIELD` and `REG_SET_FIELD` depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names generated here.
- SOC15 MMIO helpers and golden-setting macros combine this field header with register-address macros from `gc_11_5_0_offset.h`.
- Related AMDGPU graphics, GFXHUB, IMU/RLC, and SOC15 code uses the same field-name contract across ASIC variants for fields such as `GB_ADDR_CONFIG`, `DB_DEBUG2`, and `GCEA_MISC`.
- The authoritative register semantics come from AMD's generated ASIC register database; this header does not carry type, access-mode, reset-value, or side-effect metadata.

## Risks And Invariants

- The primary invariant is hardware-register fidelity. A one-bit shift or mask error can silently corrupt register programming or field decoding.
- Every complete field should normally have both a `__SHIFT` and `_MASK` macro. This chunk is not independently complete: it starts after the `DB_DEBUG` shift definitions and ends before the `RMI_UTCL1_CNTL1` mask definitions.
- Multi-bit masks must match their shifts and field widths. Examples in this chunk include topology fields in `GB_ADDR_CONFIG`, routing maps in `GCEA_*_CLI2GRP_MAP*`, urgency masks in `GCEA_IO_*_PRI_URGENCY_MASKING`, and client or VMID fields in RMI controls.
- Reserved fields such as `DB_DEBUG2__RESERVED1`, `RMI_GENERAL_STATUS__RESERVED_BIT_*`, and several spare/miscellaneous fields should not be treated as safe writable feature bits without external documentation.
- Debug, chicken, workaround, and clock-gating controls can alter hardware scheduling, cache coherency, stalls, power behavior, or error surfacing. Bulk changes are high risk even though the file is just macros.
- `GB_ADDR_CONFIG` and `GB_ADDR_CONFIG_READ` have parallel-looking fields. Consumers often read topology from these registers; mixing the writable and readback variants can produce wrong derived GPU topology.
- Repeated read/write pairs in GCEA, such as DRAM versus IO and RD versus WR controls, have similar names and masks. Copy/paste changes can compile while affecting the wrong traffic class.
- Address-block comments are documentation only; they do not scope macro names in C. Name uniqueness relies entirely on the generated register prefixes.

## Unresolved Cross-Chunk References

- Lines before 5028 contain the beginning of `DB_DEBUG`, including its field shift definitions and earlier masks. This chunk only sees the final `DB_DEBUG` masks.
- Lines after 7372 contain the remaining `RMI_UTCL1_CNTL1` shift definitions and all of its masks, followed by later RMI registers. The visible `RMI_UTCL1_CNTL1` data cannot be validated as a complete field set from this chunk alone.
- The matching address constants in `gc_11_5_0_offset.h` are outside this chunk, so absolute MMIO addresses and register instance information are unresolved here.
- Runtime programming paths for DB, CB, GCEA, SPI, and RMI registers are outside this header. This chunk identifies the field API they would consume, not when or why writes happen.
- Reset values, legal enumerations, write-one-clear behavior, privilege constraints, and hardware side effects are not represented in this generated mask header.
