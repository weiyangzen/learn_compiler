# Chunk Research: chunk_f55eceea5981_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`
Line range: 4991-7473

## Scope And Role

This chunk is a middle slice of the generated AMD GC 9.2.1 register-offset header. It contains C preprocessor register constants only: no functions, structs, enums, executable statements, or mutable storage. The visible API is made of `#define` symbols for graphics-core MMIO offsets (`mm*`) plus their `*_BASE_IDX` selectors, followed by indexed-register offsets (`ix*`) for CAC, shader debug, and DIDT blocks.

The requested range starts inside an address block that began before the chunk (`gc_gfxudec`, base address `0x30000`) and ends inside `didtind`. Within the range, 2,423 `#define` lines are visible: 1,043 `mm*` offset macros, 1,043 matching `*_BASE_IDX` macros, and 337 `ix*` indexed-register macros. The first visible symbol is `mmCP_CE_COUNTER 0x209a`; the last visible symbol is `ixDIDT_TCP_MPD_SCALE_FACTOR 0x006c`.

## APIs And Data Defined

The direct API surface is symbolic register-address data:

- `mm<REGISTER>` macros define word offsets in SOC15 GC MMIO address spaces.
- `mm<REGISTER>_BASE_IDX` macros define the base-segment index used by SOC15 register-address helpers. In this chunk the visible `mm*` registers all use base index `1`.
- `ix<REGISTER>` macros define offsets for indexed register windows. These do not have adjacent `*_BASE_IDX` macros in this header slice because the indexed access path is selected by the caller's register-space type, such as GC CAC or DIDT indexed access.

Visible address blocks and ranges:

- Continuation of `gc_gfxudec` from line 4991 through line 5334: CP command processor, draw/dispatch indirect state, ME coherency, early RLC counters, GRBM indexing, VGT/IA/WD geometry setup, PA raster/scissor/viewport controls, SPI/SQ shader controls, SX/DB/CB render backend state, texture/cache blocks, GDS, and related graphics pipeline state.
- `gc_perfddec` at lines 5335-5728, base address `0x34000`: low/high performance counter result registers for CPG, CPF, CPC, SQ, SPI, TA, TD, TCP, TCC, TCA, DB, CB, SX, PA, VGT, IA, WD, ATC, VM, RMI, and similar graphics subblocks.
- `gc_utcl2_atcl2pfcntrdec` and `gc_utcl2_vml2prdec` at lines 5729-5744: ATC L2 and VM L2 performance counter result registers.
- `gc_perfsdec` at lines 5745-6114, base address `0x36000`: performance-counter select, control, reset, status, and mask registers corresponding to the result counters above.
- `gc_utcl2_atcl2pfcntldec` and `gc_utcl2_vml2pldec` at lines 6115-6146: UTCL2/ATCL2 and VM L2 performance counter configuration, control, and result-control registers.
- `gc_rlcpdec` at lines 6147-6534, base address `0x3b000`: RLC control, status, save/restore, SRAM/GPM/GPR, CP scheduler, safe-mode, power-management, and SMU handshake registers.
- `gc_pwrdec` and `gc_ea_pwrdec` at lines 6535-6834, base address `0x3c000`: clock-gating, clock-throttling, CGTS/CGTT, CGLS, and graphics clock-control registers.
- `gc_utcl2_vmsharedhvdec` at lines 6835-6964, base address `0x3ea00`: VM, XGMI, GPA/APT, active function ID, and GPU IOV virtualization registers.
- `gc_hypdec` at lines 6965-7122, base address `0x3e000`: hypervisor-visible CP/RLC microcode, fence, interrupt, doorbell, and semaphore registers.
- `gccacind` at lines 7123-7333: indexed chip-activity/counter and power-weight registers for many graphics units, plus PCC stall/throttle pattern registers.
- `secacind` at lines 7334-7340: SE CAC indexed override/control registers.
- `sqind` at lines 7341-7386: SQ wave debug indexed registers, wave TTMP/M0/EXEC state, PC/instruction snapshots, and interrupt-word aliases.
- `didtind` starts at line 7387 and continues beyond this chunk: visible DIDT controls for SQ, DB, TD, and the beginning of TCP dynamic power/throttle configuration.

## Control Flow

There is no runtime control flow inside this chunk. The macros affect control flow indirectly when included by GC, amdgpu, and powerplay code:

1. A consumer includes `gc_9_2_1_offset.h` and the matching `gc_9_2_1_sh_mask.h`.
2. SOC15 MMIO helpers such as `RREG32_SOC15()` or `WREG32_SOC15()` receive an `mm*` register macro and use token-pasted `*_BASE_IDX` data to construct the absolute MMIO address for the GC instance.
3. Indexed-register users pass `ix*` offsets through an indirect register-space selector, for example GC CAC or DIDT indexed access in power-management tables.
4. Hardware read/write side effects occur in the consumer, not in this header.

Examples of visible integration in this repository include `gfxhub_v1_1.c`, which includes this header and reads VM/XGMI GC registers through `RREG32_SOC15(GC, 0, ...)`, and `smu7_powertune.c`, which uses `ixGC_CAC_CNTL` and many `ixDIDT_*` symbols in power-tuning register tables.

## State And Data Effects

The chunk itself has no mutable state. It is compile-time address metadata for hardware state owned by the GPU.

Consumer-visible hardware state covered by this chunk includes:

- CP command buffer, indirect buffer, draw/dispatch, index, GDS backup, and coherency state.
- Graphics pipeline state across VGT, IA, WD, PA, SPI, SQ, SX, DB, CB, TA/TD/TCP/TCC/TCA, and GDS blocks.
- Performance-monitor counter values, selectors, masks, resets, and global counter controls.
- RLC firmware/control state, CP scheduling, save/restore SRAM/GPM/GPR access, safe mode, and SMU handshakes.
- Clock-gating and power-management controls in CGTS/CGTT/CGLS/CGCG families.
- VM/XGMI, GPU IOV, hypervisor CP/RLC, fence, interrupt, doorbell, and semaphore state.
- Indexed CAC and DIDT power-throttle tuning state, plus indexed SQ wave debug state.

The `*_BASE_IDX` values are part of address calculation. An offset value alone is not enough to resolve an absolute register address; the consumer also needs the correct GC base segment for index `1` or the correct indexed register aperture.

## Dependencies

- Direct include users visible in this tree are `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h` and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c`.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`; it supplies masks and shifts for many registers named here.
- SOC15 register access infrastructure, including `soc15_common.h` and `RREG32_SOC15()`/`WREG32_SOC15()` style helpers, is required to turn `mm*` plus `*_BASE_IDX` into real MMIO accesses.
- Indexed register users depend on separate access-space selectors, visible in powerplay tables as values such as `GPU_CONFIGREG_GC_CAC_IND` and `GPU_CONFIGREG_DIDT_IND`.
- ASIC-specific correctness depends on the generated GC 9.2.1 register database. Similar-looking headers for other GC versions have overlapping names but different offsets and must not be substituted without checking the ASIC contract.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A wrong offset or base index can silently send a driver read/write to the wrong hardware register.
- `mm*` offset macros and their `*_BASE_IDX` partners must remain paired. The visible `mm*` section in this chunk is internally paired, but the first address block begins before the requested range.
- Macro names are part of the API. Many consumers use token-pasting conventions or table initializers, so renaming a macro can break compilation even when its value is unchanged.
- Duplicated numeric offsets can be intentional. For example, indexed SQ interrupt-word aliases share offset `0x20c0`; duplicate-value checks need hardware context.
- `ix*` macros use a different access path than `mm*` macros. Treating an indexed offset as an MMIO offset, or using the wrong indexed register aperture, would target the wrong state.
- Several blocks have repeated counter/control shapes. Bulk edits or regeneration diffs need to preserve the distinction between result counters, selector/control registers, indexed CAC registers, and DIDT throttle controls.
- Power and thermal tuning risk is high for `gccacind` and `didtind`: incorrect offsets can affect clock/power throttling behavior rather than merely reporting diagnostics.
- VM and hypervisor registers in `gc_utcl2_vmsharedhvdec` and `gc_hypdec` are security- and isolation-sensitive. Misaddressing these could corrupt virtualization, XGMI, interrupt, doorbell, or fence state.

## Unresolved Cross-Chunk References

- Lines before 4991 contain the start of `gc_gfxudec` and earlier CP register definitions such as the visible predecessor `mmCP_CE_IB2_OFFSET`; this chunk cannot describe that block from its beginning.
- Lines after 7473 contain the rest of `didtind`, beginning with `ixDIDT_TCP_THROTTLE_CNTL0` at line 7474, plus additional TCP/DIDT event and later indexed registers.
- Field-level semantics are outside this offset header and require `gc_9_2_1_sh_mask.h`.
- Absolute MMIO addresses require SOC15 base-address tables and helper macro definitions not present in this chunk.
- Whole-file syntactic completeness, include-guard closure, and any later address blocks are outside the requested range.
