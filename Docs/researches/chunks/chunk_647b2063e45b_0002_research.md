# Chunk Research: chunk_647b2063e45b_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_sh_mask.h`
Line range: 5207-10159

## Scope

This chunk is a middle slice of the generated GMC 7.1 register field mask/shift header. It contains only C preprocessor `#define` constants for register bitfields. There are no functions, structs, enums, inline helpers, include directives, or executable statements in the requested range.

The chunk starts inside `MC_MCBVM_PERFCOUNTER3_CFG`, after that register's `PERF_SEL` and `PERF_SEL_END` definitions from the previous chunk. It then covers MCDVM/ATC/VM perf counters, ATC/ATS translation and fault controls, VM L2/context controls, GMCON power/stutter controls, MC sequencer timing and DRAM training fields, IO PHY controls, BIST fields, MC sequencer status/supplemental/debug fields, MPLL controls, and the beginning of the `MC_IO_DEBUG_UP_*` series. The chunk ends on `MC_IO_DEBUG_UP_37__VALUE3_MASK`; the matching shift macro is on the next source line outside this range.

## APIs And Data Defined

- The public API surface is 4,953 `#define` directives: 2,477 `*_MASK` constants and 2,476 `*__SHIFT` constants.
- Macro names follow the generated AMD register-field convention `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- The constants describe bit layout only. The matching register offsets are in `gmc_7_1_d.h`, commonly using `mm<REGISTER>` names, and consumers combine those offsets with these field masks through register access helpers.
- Single-bit fields use one-bit masks such as `ENABLE`, `CLEAR`, `DISABLE_ATC`, `BUSY`, and `ENABLE_CONTEXT`; multi-bit fields use wider masks plus a shift, such as `PERF_SEL`, `VMID`, `PAGE_TABLE_BLOCK_SIZE`, DRAM timing values, PHY drive/termination values, and MPLL divider/control fields.

Major visible register families include:

- Performance counters: MCBVM tail, MCDVM counters 0-3, ATC counters 0-3, VM L2 counters 0-1, result-control registers for MC CITF/HUB/RPB/MCBVM/MCDVM/VM L2/MC ARB/ATC, and CHUB ATC counter/result definitions.
- ATC/ATS and VMID/PASID mapping: ATC VM aperture low/high/control fields, ATS enable/disable/debug/status/fault fields, default page controls, ATC L1/L2 controls and debug/status fields, and VMID0-15 PASID mappings plus update status bits.
- GMCON and VM: GMCON RENG RAM/index/execute, miscellaneous stutter/deep-sleep/register-save/power-gate fields, GMCON perf monitors, PGFSM controls, VM L2 controls/status, VM context 0/1 control/fault fields, context 0-15 page-table base addresses, invalidation request/response bits, PRT apertures, context disable bits, and VM debug/cg/identity aperture fields.
- Memory controller sequencer and DRAM timing: `MC_SEQ_CNTL*`, `MC_SEQ_DRAM*`, RAS/CAS/misc/PMG timing, read/write control, PMG command/config/auto-command, impedance controls, wakeup/training/EDC/PRBS fields, FIFO control, TX/RX framing, pad controls, BIST command/control/address/compare/data/mismatch/readback fields, perf counters, status, vendor/reserve/supplemental fields, byte/bit remap, low-power timing variants, TCG/TSM/timer/error insertion, PHY timing, MPLL/MCLK/DLL fields, and power-gating hardware/software controls.
- Debug access windows: TSM debug index/data/counters/flags/byte counters/state/breakpoint, IO debug index/data, and `MC_IO_DEBUG_UP_0` through the visible part of `MC_IO_DEBUG_UP_37`.

## Control Flow

There is no runtime control flow in this chunk. It affects control flow only indirectly through code that includes the header and uses the constants to construct register values.

The typical consuming flow is:

1. A CIK/GMC/DCE/SDMA/KFD or power-management source file includes `gmc/gmc_7_1_d.h` for register offsets and `gmc/gmc_7_1_sh_mask.h` for fields.
2. Code reads or builds a 32-bit register value using `RREG32`, `WREG32`, and helper macros such as `REG_SET_FIELD`.
3. The helper macro token-pastes the register and field names to select `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
4. The resulting value is written to hardware, or a read value is decoded for decisions, initialization, reset, VM setup, interrupt/fault handling, display resource setup, or power management.

Examples visible in nearby consumers include `gmc_v7_0.c` setting `VM_L2_CNTL`, `VM_L2_CNTL3`, `VM_CONTEXT0_CNTL`, and `VM_CONTEXT1_CNTL` fields, and `cik.c` saving/restoring GMCON registers while masking `GMCON_MISC__RENG_EXECUTE_ON_REG_UPDATE_MASK` and `GMCON_MISC__STCTRL_STUTTER_EN_MASK`.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data that control how later code manipulates hardware MMIO register bits.
- Affected hardware state includes ATC/ATS address translation behavior, VM L2 cache and fault policy, VM context enable/page-table/fault-save behavior, GMCON stutter/reset/power-gate behavior, MC DRAM timing/training/BIST state, IO PHY drive/receive/clocking controls, PLL/MCLK programming, and performance/debug counter selection and capture.
- Several register groups encode repeated instance state. VM contexts, VMID/PASID mappings, perf counter instances, data channels `D0/D1`, byte/bit lanes, BIST data words, and IO debug slots all rely on exact instance numbers in macro names.
- Mask/shift pairs are expected to be used together. Using a mask from one generated ASIC revision with a shift from another, or using a `gmc_7_1_d.h` offset with another revision's mask header, can compile but program the wrong bitfield.

## Dependencies

- Direct include users found in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/cik.c`, `cik_sdma.c`, `gmc_v7_0.c`, `amdgpu_amdkfd_gfx_v7.c`, `dce_v8_0.c`, `sdma_v2_4.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce80/dce80_resource.c`, and powerplay files `ci_baco.c` and `ci_smumgr.c`.
- The matching offset/header dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_7_1_d.h`, included alongside this file by the visible consumers.
- Register manipulation depends on AMDGPU/DC helper macros and functions such as `RREG32`, `WREG32`, `REG_SET_FIELD`, and `REG_GET`-style helpers. This chunk provides the generated field constants those helpers expand to.
- Neighbor GMC mask headers, especially `gmc_7_0_sh_mask.h`, define similar field names and values for related ASICs. They are useful comparison references but are separate hardware contracts.
- Runtime semantics depend on external hardware documentation or generator inputs for GMC 7.1; this header records the generated result but not the source schema or rationale.

## Risks And Invariants

- Numeric fidelity is the main invariant. A changed mask or shift silently changes hardware programming while preserving C syntax and often preserving compilation.
- Exact macro spelling is an API. Token-pasting consumers depend on register and field names matching offset macros and helper expectations.
- Mask/shift pairing must stay intact. Most fields appear as adjacent `MASK` and `SHIFT` definitions; chunk boundaries can split a pair or a repeated register block.
- Some fields are safety-critical for memory management and reset paths: VM context/fault fields can affect GPU virtual memory behavior, ATS/ATC fields can affect translation/fault routing, and GMCON/MC sequencer/PHY fields can affect memory controller stability.
- Repeated generated blocks are easy to mis-edit. Copying a field between VM contexts, perf counter instances, D0/D1 channels, byte lanes, BIST data words, or IO debug entries could compile but address the wrong hardware lane or instance.
- Debug, test, BIST, training, and PLL/PHY fields can be hazardous if enabled unintentionally by consumers; the header does not encode access restrictions or sequencing requirements.
- This line range is not a standalone complete header. It lacks the include guard open/close and includes partial register groups at both ends.

## Unresolved Cross-Chunk References

- Lines 5203-5206 immediately before this chunk contain `MC_MCBVM_PERFCOUNTER3_CFG__PERF_SEL` and `PERF_SEL_END` mask/shift definitions. This chunk contains only the later `PERF_MODE`, `ENABLE`, and `CLEAR` fields for that same register.
- Line 10160 immediately after this chunk contains `MC_IO_DEBUG_UP_37__VALUE3__SHIFT`; lines after that continue with `MC_IO_DEBUG_UP_38` and likely the rest of the IO debug register series.
- Earlier chunks define the file license, include guard, initial register-field blocks, and the missing beginning of the MCBVM performance-counter group.
- Later chunks define the remainder of IO debug and any subsequent GMC 7.1 register-field blocks plus the closing include guard.
- The offset definitions in `gmc_7_1_d.h`, the implementations of `REG_SET_FIELD`/`REG_GET` helpers, and the actual C call paths that sequence these hardware writes are outside this chunk.
