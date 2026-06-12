# Chunk Research: chunk_d36b208c0ec0_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`
Line range: 4981-7473

## Scope

This chunk is a middle slice of the generated AMD GC 12.0.0 register-offset header. It contains preprocessor constants only: 2,401 `#define` lines in the requested range, representing 1,201 register-offset macros and 1,200 matching `*_BASE_IDX` macros. There are no functions, structs, enums, executable statements, or include directives in this slice.

The visible macro contract is the same as the rest of the file: each `reg...` symbol maps a hardware register name to a hexadecimal offset, and the adjacent `reg..._BASE_IDX` symbol selects the register base table index used by AMDGPU register access helpers. Most CP/RLC/GC power-domain registers in this chunk use base index `1`; shader-engine registers near the end use base index `0`.

## APIs and Exported Symbols

The API surface is the set of C preprocessor symbols made available by including `gc/gc_12_0_0_offset.h`. Important visible families include:

- `regCP_MEC_*`, `regCP_GFX_RS64_*`, `regCP_CPC_*`, `regCPF_*`, and `regCPG_*`: command processor, MEC, graphics RS64, CPC, CPF, and CPG offsets.
- `regRLC_*`: a large run list controller and power-management group, including SPM counters, SRAM/controller control, firmware interface, save/restore, shadowing, debug, clock, power-gating, and SMU messaging registers.
- `regGCR_*`, `regCHA_*`, `regCHC_*`, `regGC_*`, `regGL2*`, `regGDFLL_*`, `regGRTAVFS_*`, `regRTAVFS_*`, `regXVMIN_*`: graphics cache, channel, GL2, DfLL, voltage/frequency, and related register offsets.
- `regGRBM*`, `regPA_*`, `regSQ*`, `regSPI_*`, `regSX_*`, and `regSPIRA_*`: graphics register bus manager, primitive assembler, shader queue, shader processor interpolator, shader export, and related shader-engine debug/status offsets.
- Address-block comments segment the slice into generated hardware blocks such as `gc_gfx_cpwd_cpwd_chdec`, `gc_gfx_cpwd_cpwd_gl2dec`, `gc_gfx_cpwd_cpwd_perfddec`, `gc_gfx_cpwd_cpwd_perfsdec`, `gc_gfx_cpwd_cpwd_rlcdec`, `gc_gfx_cpwd_cpwd_rlcsdec`, `gc_gfx_se_gfx_se_sqdec`, and `gc_gfx_se_gfx_se_shsdec`.

These symbols are compile-time constants, not callable APIs. Downstream code can use them in register read/write macros, packet builders, firmware setup, debug code, and tables that need GC 12.0.0 MMIO offsets.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is source-order macro declaration:

- The chunk begins in the middle of the CP MEC general-purpose register group with `regCP_MEC_GP1_HI_BASE_IDX` at line 4981.
- It continues through CP MEC local aperture, RS64 interrupt/performance, and DC aperture definitions.
- It transitions into CP graphics RS64, CPWD, GL2, performance, GDFLL/XVMIN/GRTAVFS/RTAVFS, hypervisor, RLC, PSP, power, IMU, GRBM, PA, SQ, SX, and SPI register groups using generated address-block comments as separators.
- It ends in the middle of the SPI load-balancer data group with `regSPI_LB_DATA_PERWGP_WAVE_CS` at line 7473.

The order matters for human audit and generated-header diffing, but C consumers see a flat macro namespace after preprocessing.

## State and Data Model

The state represented here is static hardware address metadata:

- Register offsets are encoded as literal hexadecimal constants, for example CP MEC offsets around `0x2914`, RLC/CPWD offsets around `0x3b000`-`0x3f000`, and shader-engine offsets around `0x1000`-`0x1287`.
- `*_BASE_IDX` macros indicate which base address domain a register belongs to. The visible CPWD/RLC/power/IMU region generally uses `1`; shader-engine GRBM/PA/SQ/SX/SPI region entries use `0`.
- Address-block comments provide generated grouping metadata and base addresses, but they do not participate in preprocessing or runtime behavior.
- Some logical register arrays are represented by repeated numbered macros, including MEC GP registers, DC apertures, CP GFX RS64 GP registers, RLC scratch/restore/shadow/debug registers, GL2A/GL2C perf counters, SQ watch registers, SPI CU masks, SPI waveform lifetime status entries, and SPI active-count/load-balancer registers.

Because this is a generated offset file, the key invariant is that every usable `reg...` macro should have a matching `reg..._BASE_IDX` macro and should agree with the hardware XML/source database used to generate the AMDGPU ASIC register headers.

## Dependencies

This chunk has no direct textual includes or local type dependencies. It depends implicitly on:

- The file-level include guard and license/header emitted outside this chunk.
- AMDGPU register access conventions that consume `(offset, base_idx)` pairs, typically through macros and helpers in driver code.
- Neighbor headers for related metadata: field masks/shifts, defaults, and other GC versions under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/`.
- Source files that include this header, including visible consumers such as `amdgpu/gfx_v12_0.c`, `amdgpu/soc24.c`, `amdgpu/amdgpu_amdkfd_gfx_v12.c`, `amdgpu/sdma_v7_0.c`, `amdgpu/mes_v12_0.c`, `amdgpu/gfxhub_v12_0.c`, and `amdgpu/imu_v12_0.c`.

Downstream code will normally combine these offset constants with mask/shift headers or firmware-facing register tables. This chunk alone does not describe bit layouts or default values.

## Risks and Maintenance Notes

- Generated macro drift is the main risk. A wrong offset or base index can redirect MMIO access to the wrong register block and cause device bring-up, firmware, power-management, debug, or shader-engine failures.
- The chunk boundary splits macro pairs. Line 4981 is the `BASE_IDX` for `regCP_MEC_GP1_HI`, whose offset macro is immediately before this chunk. Line 7473 defines `regSPI_LB_DATA_PERWGP_WAVE_CS`, while its `BASE_IDX` is immediately after this chunk.
- Consumers may rely on exact symbol names matching other generated headers. Renaming or normalizing the macros manually would break compile-time references.
- Address-block comments are useful audit landmarks, but they are not enforced by the compiler. Misplaced generated comments could hide base-domain mistakes during review.
- The repeated numbered groups make off-by-one generation errors plausible. Arrays such as DC apertures, SQ watch registers, SPI CU masks, and SPI lifetime/status registers should be checked against upstream generated data rather than edited by hand.

## Unresolved Cross-Chunk References

- Previous chunk: `regCP_MEC_GP1_HI` at line 4980 is paired with `regCP_MEC_GP1_HI_BASE_IDX` at this chunk's first line.
- Previous chunk: the enclosing address block and earlier CP MEC register groups start before line 4981, so this chunk cannot by itself identify the exact block comment for the opening CP MEC sequence.
- Next chunk: `regSPI_LB_DATA_PERWGP_WAVE_CS_BASE_IDX` at line 7474 completes the macro pair that starts at this chunk's final line.
- Next chunk: additional SPI shader-program and user-data register groups continue after the visible `gc_gfx_se_gfx_se_shsdec` block.
- Whole-file merge should reconcile this chunk with the file-level include guard, the `ix...` indexed-register definitions near the end of the file, and adjacent GC version headers to describe the complete exported register namespace.
