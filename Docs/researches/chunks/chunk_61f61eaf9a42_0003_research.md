# Chunk Research: chunk_61f61eaf9a42_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`
Line range: 4994-7475

## Scope

This chunk is a middle slice of the generated AMD GC 9.1 register offset header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries are introduced inside this range.

The slice defines 2,422 `#define` entries. Most visible direct-register macros use the generated `mmREGISTER` and `mmREGISTER_BASE_IDX` pattern, where the first macro is the register offset token and the paired `_BASE_IDX` macro selects the SOC15 register base index. The later indirect-register groups use `ixREGISTER` names and do not carry `_BASE_IDX` companions because they are addressed through an indirect index/data aperture.

The range begins inside the `gc_gfxudec` address block that started earlier in the file and ends inside the `didtind` indirect block, so both boundaries are intentionally incomplete at chunk scope.

## APIs And Data Defined

The preexisting `gc_gfxudec` block, with base address `0x30000`, continues from line 4994 through line 5372. The chunk-local start is the `_BASE_IDX` companion for `mmCP_DMA_PFP_SRC_ADDR`; the address macro itself is on the previous line outside this chunk. Visible `gc_gfxudec` register families include command processor DMA, IB/ring offsets, CE and ME coherency registers, completion status, indirect draw/dispatch/index/GDS backup addresses, RLC GPM performance counts, `GRBM_GFX_INDEX`, VGT draw/streamout/tessellation controls, WD/IA/SQ/SPI/TA/TCP/SQC/SX/PA/DB/CB/GDS graphics-pipeline state, and the first SPI configuration registers.

The `gc_perfddec` block starts at line 5375 with base address `0x34000` and defines 390 counter result macros. It covers low/high counter result pairs for CPG, CPC, CPF, RLC, SQ, SPI, GRBM, GRBM_SE, TCC, TCP, TD, TA, GDS, VGT, PA, SC, SX, DB, CB, ATC, MC VM L2, TCA, and RMI units. These are result/readback offsets rather than selector/control offsets.

Two small UTCL2/VM performance readback blocks follow: `gc_utcl2_atcl2pfcntrdec` at line 5769, base `0x35400`, defines `mmATC_L2_PERFCOUNTER_LO/HI`; `gc_utcl2_vml2prdec` at line 5777, base `0x35420`, defines `mmMC_VM_L2_PERFCOUNTER_LO/HI`.

The `gc_perfsdec` block starts at line 5785 with base address `0x36000` and defines 362 performance-selector and performance-control macros. It mirrors many of the result families in `gc_perfddec` with `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, `*_PERF_COUNTER_CNTL`, `*_PERFCOUNTER*_CFG`, and related control registers for CPG, CPC, CPF, RLC, SQ, SPI, GRBM, TCC, TCP, TD, TA, GDS, VGT, PA, SC, SX, DB, CB, ATC, MC VM L2, TCA, and RMI.

The `gc_utcl2_atcl2pfcntldec` block at line 6151, base `0x37500`, defines ATC L2 performance counter configuration registers and result-control. The `gc_utcl2_vml2pldec` block at line 6161, base `0x37530`, defines eight MC VM L2 performance counter configuration registers plus result-control.

The `gc_rlcpdec` block starts at line 6183 with base address `0x3b000` and defines 336 RLC-related macros. It covers RLC control/status/safe mode, SMU/RLC response, firmware and ucode loading windows, RLC/CP/ME/PFP jump tables and save/restore controls, clear-state and shadow areas, SRAM and cache controls, performance monitor controls, queue and global control, GPU IOV interrupt/status registers, and debug/status helpers.

The `gc_pwrdec` block starts at line 6523 with base address `0x3c000` and defines 278 power/clock-gating macros. It includes `CGTS_*` control/status registers for shader arrays, CUs, TCC, TCP, DB, CB, PA, SPI, SQ, TA, TD, VGT, WD, GDS, and RLC-related blocks, plus many `CGTT_*_CLK_CTRL` and `*_SCLK_CTRL` clock-control entries.

The `gc_ea_pwrdec` block at line 6805, also base `0x3c000`, defines `mmGCEA_CGTT_CLK_CTRL` and its base index. The `gc_utcl2_vmsharedhvdec` block at line 6811, base `0x3ea00`, defines 122 virtualization-facing VM macros: per-VF framebuffer size/offset registers for VF0 through VF15, aggregate VM aperture registers, and per-VF `VM_CONTEXT*_CNTL2` and `VM_PCIE_ATS_CNTL` registers. It also includes `mmUTCL2_CGTT_CLK_CTRL`.

The `gc_hypdec` block starts at line 6937 with base address `0x3e000` and defines 138 hypervisor-oriented CP/RLC macros. Several aliases intentionally share offsets, such as `mmCP_HYP_PFP_UCODE_ADDR` and `mmCP_PFP_UCODE_ADDR` at `0x5814`, and ME RAM read/write address aliases at `0x5816`. The block covers CP PFP/ME ucode address/data windows, MEC/RS64 ucode windows, interrupt and queue controls, pipe stat selection, queue reset controls, RLC GPU IOV controls, VF/PF queue windows, and SDMA busy status.

The `gccacind` indirect block starts at line 7079 with base address `0x0` and defines 212 `ixGC_CAC_*` macros. These describe GC current/activity counter indirect indices: global control and override registers, per-block CAC weights, per-block accumulators, and override registers for CP, DB, GDS, IA, LDS, PA, RLC, SC, SPI, SQ, SX, TA, TCP, TD, TCA/TCC, VGT, WD, UTCL1, and UTCL2 walker groups.

The `secacind` indirect block at line 7295 defines the three SE CAC indirect indices `ixSE_CAC_CNTL`, `ixSE_CAC_OVR_SEL`, and `ixSE_CAC_OVR_VAL`. The `sqind` indirect block at line 7302 defines 42 SQ debug/wavefront indices, including local debug status, wave mode/status/trap state, wave hardware ID, GPR/LDS allocation, PC and instruction words, IB debug/flush state, TTMP0 through TTMP15, M0, EXEC low/high, and several interrupt-word aliases that all map to `0x20c0`.

The `didtind` indirect block begins at line 7348 and is incomplete in this chunk. Visible `ixDIDT_*` macros cover SQ, DB, TD, TCP, and DBR control groups through `ixDIDT_DBR_EDC_ROLLING_POWER_DELTA`. Each group follows a repeated pattern of CTRL0/1/2/3, stall control, tuning control, auto-release control, stall patterns, weight groups, EDC control/threshold/status/delay/overflow, and rolling power delta.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time effect is macro substitution after consumers include this header.

Typical consuming flow is:

1. A GC 9.1 source file includes `gc/gc_9_1_offset.h`.
2. Driver code passes a visible `mm...` macro to SOC15 MMIO helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, or `WREG32_SOC15`, with the matching `_BASE_IDX` macro available to generated helper expressions.
3. Driver code passes a visible `ix...` macro to an indirect register helper for GC CAC, SE CAC, SQ, DIDT, or similar indirect spaces.
4. Bit layout comes from matching shader-mask headers, while this chunk supplies the register index or offset token.

Some control-relevant hardware domains are visible even though this file has no branches: CP DMA and indirect buffer setup, RLC enable/safe-mode/firmware controls, performance counter selector/result routing, virtualization per-VF VM control, hypervisor queue controls, clock gating, CAC accounting, SQ wave debug access, and DIDT power-throttling controls.

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. Its constants describe mutable GPU hardware state and readback windows.

Direct `mm...` macros in this range identify SOC15 GC register offsets for command submission, graphics pipeline state, performance counters, RLC firmware/state save/restore, power and clock gating, virtualization, and hypervisor queue management. Incorrect values would cause a consumer to access the wrong hardware register.

Indirect `ix...` macros identify indices inside indirect register spaces. These are especially sensitive to the matching index/data aperture selected by the caller: a GC CAC index must be used with a GC CAC indirect access path, SQ wave indices with SQ indirect debug access, and DIDT indices with DIDT access helpers.

`_BASE_IDX` macros are all visible as `1` in this range for direct `mm...` registers. Consumers that construct SOC15 offsets rely on these paired base-index macros as part of the generated register API.

## Dependencies

The header-level dependency is the file include guard and license block outside this chunk. The previous visible address block context is `gc_gfxudec`, base address `0x30000`, which starts at line 4763.

The only direct C include found in the local tree for this exact header is `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c`, which includes `gc/gc_9_1_offset.h` alongside MP 10.0 and SDMA 4.1 offset headers. In the inspected file, no chunk-local GC macro names were referenced directly; the include appears to provide ASIC register namespace availability for the PSP v10.0 implementation.

Other generation-shared AMDGPU and power-management code uses same-spelled register APIs, such as `mmRLC_CNTL`, `mmCGTS_SM_CTRL_REG`, `ixGC_CAC_CNTL`, and `ixDIDT_SQ_CTRL0`, but those call sites may bind to different generation headers depending on the compilation unit. The offset macros in this chunk must be interpreted as GC 9.1-specific values, not as universal addresses.

Bitfield dependencies live in matching `*_sh_mask.h` headers, for example masks/shifts for `RLC_CNTL` or `DIDT_SQ_CTRL0`. Default reset values live in matching `*_default.h` headers. This chunk does not define masks, shifts, defaults, access widths, or side-effect semantics.

Common register-access dependencies include AMDGPU SOC15 register helpers for `mm...` direct registers and indirect access helpers for `ix...` registers. The macro spelling is part of the generated ABI because token-pasting helpers and register tables commonly depend on exact names.

## Risks And Invariants

Exact numeric fidelity is the primary invariant. A single wrong offset or index can silently redirect MMIO or indirect accesses to unrelated GPU state.

The paired `mmREGISTER` and `mmREGISTER_BASE_IDX` naming convention must remain aligned. This chunk starts with an orphaned `_BASE_IDX` companion because the matching `mmCP_DMA_PFP_SRC_ADDR` macro is on line 4993 outside the requested range; chunk-local validation must not treat that as a header defect.

Repeated families must remain in order and preserve suffixes. Examples include performance counter low/high pairs, per-counter selector/config blocks, per-VF VM controls, repeated CU/TCC/clock-gating controls, SQ TTMP registers, and DIDT unit groups. Reordering or renaming can compile while breaking generated tables or hardware programming assumptions.

Alias offsets are intentional in several places. SQ interrupt-word aliases all map to `0x20c0`, and the hypervisor CP block has multiple public names for shared ucode/RAM address and data windows. Deduplication would remove meaningful API names.

Indirect register indices are not interchangeable across blocks even when numeric values overlap. `ixGC_CAC_CNTL`, `ixSE_CAC_CNTL`, and `ixDIDT_SQ_CTRL0` all use index `0x0000` in different indirect spaces.

This is generated hardware contract data. Manual edits risk divergence from the authoritative register database, matching mask/default headers, and similar GC 9.x headers.

## Unresolved Cross-Chunk References

Line 4994 is `mmCP_DMA_PFP_SRC_ADDR_BASE_IDX`; the corresponding `mmCP_DMA_PFP_SRC_ADDR` definition is line 4993, just before this chunk.

Lines before 4994 contain the beginning of the `gc_gfxudec` block, including the address-block comment and earlier CP, GDS, VGT, SPI, SQ, PA, DB, CB, and related register definitions.

The `didtind` block continues after line 7475 with `ixDIDT_SQ_STALL_EVENT_COUNTER`, `ixDIDT_DB_STALL_EVENT_COUNTER`, `ixDIDT_TD_STALL_EVENT_COUNTER`, `ixDIDT_TCP_STALL_EVENT_COUNTER`, and `ixDIDT_DBR_STALL_EVENT_COUNTER`, followed by the header's closing `#endif`.

The actual register field masks, reset defaults, access helper implementations, and hardware programming call sites are outside this chunk. Absolute MMIO behavior also depends on SOC15 base-address handling outside this header, even though address-block comments provide block base hints.
