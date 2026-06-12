# Chunk Research: chunk_505555aa98fe_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 7184-9544

## Overview

This chunk is a generated GC 9.4.3 ASIC register shift/mask header fragment. It contains preprocessor constants only: no functions, structs, enums, includes, or conditional compilation appear in the requested range.

The visible range exports 2,183 register-field macros: 1,090 `__SHIFT` constants and 1,093 `_MASK` constants. The line range begins inside the `GCEA_IO_WR_PRI_AGE` register field list and ends inside `UTCL2_CE_ERR_STATUS_HI`, so both boundaries require adjacent chunks for complete register coverage.

The chunk spans several generated address blocks:

- `xcd0_gc_ea_gceadec2`: GCEA arbitration, queueing, DRAM/IO priority, SDP credit/reserve, misc, latency sampling, perf counter, MAM, DSM, TCC/XBR, probe, error, backdoor credit, and enable fields.
- `xcd0_gc_ea_pwrdec`: GCEA clock-gating control.
- `xcd0_gc_rmi_rmidec`: RMI general control/status, subblock status, XBAR, probe, UTC/XNACK, UTCL1, TCIW formatter, scoreboard, clock, and spare registers.
- `xcd0_gc_utcl2_atcl2dec`: ATC L2 translation/cache control, status, DSM, clock/power, and CE/UE error fields.
- `xcd0_gc_utcl2_vml2pfdec`: VM L2 control/status, dummy/protection-fault handling, context identity aperture, bank selection, cache parity, clock gating, VML2/UTCL2 ECC control/status, and CE/UE error fields.

## APIs

The exported API is the generated macro namespace consumed by AMDGPU/KFD register helpers:

- Each hardware field is encoded as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Values are hexadecimal integer constants; masks use the `L` suffix and are intended for 32-bit MMIO bit extraction/composition.
- Register comments such as `//GCEA_SDP_ARB_DRAM` and address-block comments separate hardware blocks but do not affect preprocessing.

Main macro families visible in this chunk:

- `GCEA_IO_*` covers read/write priority queueing, fixed priority, urgency, per-CID urgency masking, quantized priority, and the tail of write priority aging from the previous chunk.
- `GCEA_SDP_*` covers DRAM/final arbitration weights, DRAM/IO priority classification, command/data credit configuration, tag/VCC/VCD reserve thresholds, request chaining/combining, backdoor credits, and SDP enable.
- `GCEA_MISC`, `GCEA_MISC2`, `GCEA_LATENCY_SAMPLING`, `GCEA_MAM_CTRL*`, and `GCEA_DSM_CNTL*` expose EA/GCEA configuration, latency sampling controls, memory access module controls, and DSM selection/injection controls.
- `GCEA_PERFCOUNTER*` and `GCEA_PERFCOUNTER_RSLT_CNTL` expose counter result and selector fields.
- `GCEA_UE_ERR_STATUS_*`, `GCEA_CE_ERR_STATUS_*`, and `GCEA_ERR_STATUS` expose uncorrectable/correctable error address, memory ID, counters, poison/fed/fue/interrupt, and reserved status fields.
- `RMI_*` covers request-management interface controls, status, XBAR arbitration, UTCL1 behavior, UTC unit/XNACK controls, TCIW formatter, scoreboard controls/status, clocks, debug, and spare fields.
- `ATC_L2_*` covers ATC L2 translation request counts, cache modes, invalidation/status, DSM controls for 4K/32K/2M pages, memory power, clock gating, and CE/UE error capture.
- `VM_L2_*`, `VM_DUMMY_PAGE_FAULT_*`, and `VM_L2_PROTECTION_FAULT_*` cover VM L2 enable/cache/fault controls, fault addresses/status, default fault address, identity aperture/physical offset, bank selection, parity, and clock gating.
- `VML2_*`, `VML2_WALKER_*`, and `UTCL2_*` cover memory ECC index/control/status, EDC mode/configuration, and CE/UE error status for VM L2, walker, and UTCL2 memories.

No callable C API is implemented here. Consumers combine these macros with matching offset symbols from `gc_9_4_3_offset.h` and helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, and `WREG32_SOC15`.

## Control Flow

There is no runtime control flow in this chunk. Its only behavior is compile-time preprocessor substitution.

The ordering mirrors the generated hardware register map:

1. The range starts with the remaining masks for `GCEA_IO_WR_PRI_AGE`.
2. GCEA priority, arbitration, credit, misc, performance, MAM, DSM, probe, error, SDP, and power-control registers follow.
3. RMI register definitions follow under `xcd0_gc_rmi_rmidec`.
4. ATC L2 register definitions follow under `xcd0_gc_utcl2_atcl2dec`.
5. VM L2 protection-fault and ECC/error definitions follow under `xcd0_gc_utcl2_vml2pfdec`.
6. The range stops before the last two `UTCL2_CE_ERR_STATUS_HI` masks and before the next `xcd0_gc_utcl2_vml2vcdec` address block.

Runtime control is supplied by driver code that includes this header. For example, `gfxhub_v1_2.c`, `gfx_v9_4_3.c`, `amdgpu_amdkfd_gc_9_4_3.c`, and `kfd_device_queue_manager_v9.c` include this generated mask header or its matching offset header and use generic AMDGPU register helpers to read, write, and update fields.

## State

This chunk defines static hardware state layout rather than mutable software state. The constants describe which bits in MMIO registers represent each hardware field.

Important state groups visible in the chunk:

- EA/GCEA scheduling state: group queueing/fixed/urgency coefficients, CID urgency masks, quantized priority thresholds, DRAM/final arbiter weights, priority mappings, and request chain/override controls.
- Credit and reserve state: SDP command/data/misc credits, tag reserve, VCC/VCD reserve, XBR credits, XBR max-burst, and backdoor credit overrides.
- Diagnostics and performance state: GCEA latency sampling, performance counter selector/result/control fields, probe map/control fields, RMI probe control, RMI scoreboard status, and RMI subblock status registers.
- Memory access and DSM state: MAM controls, MAM control extensions, DSM controls for data/memory injection selection and delay counters, ATC L2 DSM index/control fields for multiple page sizes, and ATC/VM L2 cache configuration.
- VM/protection state: VM L2 enable/cache/cache invalidation, dummy page fault control/address, protection fault clearing/default/interrupt behavior, protection fault status/address/default address, identity aperture, physical offset, bank-select reserved CIDs, and VM L2 MM group real-time class fields.
- Error/ECC state: GCEA, ATC L2, VML2, VML2 walker, and UTCL2 CE/UE error address/status/counter fields, memory ECC index/control/status, EDC modes, error injection controls, poison/FED/FUE bits, and valid/address-valid flags.
- Power/clock state: GCEA ICG control, ATC L2 memory power light sleep, ATC/VM L2 clock-gating and busy controls, and RMI clock controls.

The repeated `RD`/`WR`, `GROUP0` through `GROUP3`, `CID0` through `CID31`, and VML2/VML2-walker/UTCL2 variants are part of the hardware ABI. They should be treated as distinct API symbols even when the numeric field layouts are parallel.

## Dependencies

This chunk depends on the rest of `gc_9_4_3_sh_mask.h` for the include guard, earlier register definitions, and later continuation of the final register group. It also depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`; masks and shifts are only useful when paired with the generated register offsets for the same ASIC generation.

Visible downstream dependencies include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c`, which includes the GC 9.4.3 offset and mask headers for graphics hub setup.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c`, which includes the same generated headers for GC 9.4.3 graphics block programming.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, which includes the generated headers for KFD/AMDGPU GC 9.4.3 integration.
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v9.c`, which includes this mask header for GFX9-era KFD queue/device programming.

Related generated headers for MMHUB/GMC contain similarly named `VM_L2_PROTECTION_FAULT_*` and `ATC_L2_*` fields, but those are separate hardware blocks or ASIC generations. Numeric values should not be inferred across those headers.

## Risks

- The chunk starts at line 7184 in the middle of `GCEA_IO_WR_PRI_AGE`; the `__SHIFT` macros and earlier masks for that register are in the previous chunk. A standalone merge that starts here would expose only a partial register definition.
- The chunk ends at line 9544 in the middle of `UTCL2_CE_ERR_STATUS_HI`; `POISON_MASK` and `RESERVED_MASK` appear after the requested range. The next chunk is required for a complete CE high-status definition and for the following VM context block.
- These constants directly control MMIO bit packing/unpacking. A wrong shift or mask can silently write the wrong hardware field and affect memory protection, fault handling, cache behavior, power gating, performance counters, or error reporting.
- Many fields are protection- or reliability-sensitive: VM L2 fault defaults/interrupts, identity aperture, dummy page fault address, ECC injection/control, EDC bypass/propagation, poison, CE/UE counters, FED/FUE bits, and address-valid flags.
- Large repeated field families create copy/paste and generation risks. Examples include CID urgency masks, VM L2 MM group real-time classes, DSM page-size variants, VML2 versus VML2 walker versus UTCL2 ECC/error families, and read/write priority pairs.
- Some fields use `RESERVED` masks and hardware-specific names. Driver code should not repurpose or rename them casually, because generated macro names may be referenced by mechanical register-field tables.
- The file is generated hardware-description material. Manual edits can desynchronize it from the offset header, register database, or firmware/hardware documentation.

## Unresolved Cross-Chunk References

- Lines before 7184 define the beginning of `GCEA_IO_WR_PRI_AGE`, including its shift constants and earlier masks.
- Lines after 9544 define the remaining `UTCL2_CE_ERR_STATUS_HI` masks and the next `xcd0_gc_utcl2_vml2vcdec` address block beginning with `VM_CONTEXT0_CNTL`.
- Earlier chunks provide the file-level include guard, license, initial address blocks, and prior GC/GCEA register families.
- Later chunks are needed for VM context control, page-table, aperture, invalidate, and additional GC register groups that follow the VML2PF block.
- Runtime meaning depends on the matching `gc_9_4_3_offset.h` offsets and AMDGPU/KFD helper code that combines offsets with these shift/mask constants.
