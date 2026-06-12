# Chunk Research: chunk_fb7a6f8206c9_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`
Line range: 7449-9972

## Scope

This chunk is a generated AMD GC 10.3.0 register-offset header segment. It contains only preprocessor constants: `mm...` register offset macros and matching `mm..._BASE_IDX` macros, with address-block comments used as grouping metadata. There are no C functions, structs, enums, runtime branches, or local includes in this slice.

The chunk starts inside the previous `CP_MES` register block and ends inside `gc_hypdec`, so both edges require neighboring chunks for full block context.

## APIs and Definitions

The public surface is the set of macros exported to AMDGPU/DRM code that programs GC hardware registers:

- Register offset macros such as `mmGUS_IO_RD_COMBINE_FLUSH`, `mmRLC_CNTL`, `mmCGTT_CP_CLK_CTRL`, and `mmCP_HYP_PFP_UCODE_ADDR`.
- Matching base-index macros such as `mmGUS_IO_RD_COMBINE_FLUSH_BASE_IDX`; every visible base-index value in this chunk is `1`.
- Address-block comments partition the constants by hardware decode region and list a block base address, but the C-visible API remains the macro names and values.

Major visible address blocks and macro families:

- Lines 7449-7473 continue a prior block with the tail of `CP_MES`: general-purpose registers `GP6` through `GP9`, MES data-memory index/data registers, performance count control, and pending-interrupt status.
- `gc_gusdec` at base `0x33000`: `GUS` IO/DRAM priority, queueing, urgency, quantization, SDP credit/reserve/request controls, misc/error/latency status, L1 channel/SA traffic counters, and write-response FIFO control.
- `gc_gl1dec`, `gc_chdec`, and `gc_gl2dec`: GL1/CH/GL2 arbitration, burst masks, pipe steering, status, GL2 cache control, address-match, writeback/invalidate, soft reset, and lookup-buffer counter controls.
- `gc_perfddec`: low/high performance counter result registers for CP, GRBM, GE, SPI, SQ, TCP, GDS, GL2, CH, CB/DB, RLC, RMI, UTCL1, GCR, PA, GL1A, CHA, and GUS.
- VM L2 and SDMA performance result blocks: `gc_gcvml2prdec`, `gc_gcvml2perfddec`, and `gc_sdma0` through `gc_sdma3` result counters.
- `gc_perfsdec`: performance-counter select/config/mode/window/result-control registers for the same broad graphics/performance domains.
- VM L2 and SDMA performance select/config blocks: `gc_gcvml2pldec`, `gc_gcvml2perfsdec`, and `gc_sdma0` through `gc_sdma3` selector/config registers.
- `gc_grtavfsdec`: RTAVFS indirect register address/data, pattern, command/status, direct-request, temperature, and clock-control aliases under both `GRTAVFS` and `RTAVFS` names.
- `gc_rlcdec`: the largest block in this chunk, covering RLC control/status, safe-mode handshakes, timers, interrupts, microcode controls, debug/GPM state, clock counters, power-gating and clock-gating controls, save/restore memory programming, SRAM/JTAG access, SRM/DRM registers, PACE/scratch controls, reserved SMU messages, RLCV/SMU messages, SMU GRBM/GFXCLK controls, virtual function controls, doorbells, and XT doorbell data.
- `gc_rlcrdec`: RLC SPP CAM and PACE scratch address/data accessors.
- `gc_rlcsdec`: RLC secure/secondary decoder registers, including decoder boundaries, exception/general registers, CGCG and SMU GFXCLK controls, deep-sleep controls, GPM status, IOV status, GRBM reset/idle controls, power-brake controls, interrupt-handler registers, SPM/SQTT mode, bootload status/ID, KMD log controls, and `DEC_END`.
- `gc_pwrdec`: power and clock-gating controls for CGTS, CGTT clocks across SPI/PC/BCI/VGT/IA/WD/GS/PA/SC/SQ/SX/TCPI/GDS/DB/CB/GL2/CP/RLC/RMI/TCPF/GCR/UTCL1/GCEA/SE/GC/GRBM/GUS/PH domains.
- `gc_hypdec`: begins hypervisor-visible CP microcode address/data aliases for PFP, ME, and CE. The block continues after this chunk.

## Control Flow

There is no executable control flow. Consumers choose register names at compile time, and register accessor macros/functions elsewhere expand these constants into MMIO indices. The only sequencing implied by this chunk is hardware/register-layout ordering, not C execution order.

## State

The state represented here is static hardware register identity:

- Offset values are fixed numeric register indices for GC 10.3.0.
- `_BASE_IDX` values identify the register base aperture used by the AMD register-access framework; all visible entries use base index `1`.
- Several logical aliases intentionally share one offset, for example `mmGRTAVFS_RTAVFS_REG_ADDR` and `mmRTAVFS_RTAVFS_REG_ADDR`, `mmRLC_GPM_STAT` and `mmRLC_RLCS_GPM_STAT`, and the `CP_HYP_*` names that alias non-HYP CP microcode registers at the end of the chunk.

## Dependencies

This header depends on the generated AMD register naming contract used throughout the AMDGPU driver:

- Callers must include the correct ASIC-specific offset header for GC 10.3.0 before using these `mm...` names.
- Bitfield semantics are not present here; callers need sibling mask/shift headers or hardware documentation to interpret register contents safely.
- Register access helpers elsewhere must combine the offset macro and matching `_BASE_IDX` correctly. This chunk provides names and indices only, not read/write policy, reset values, or synchronization rules.

## Risks

- Manual edits are high risk because these constants mirror hardware decode tables; a one-value drift silently redirects MMIO to another register.
- The chunk starts on `mmCP_MES_GP6_LO_BASE_IDX`, while the paired `mmCP_MES_GP6_LO` definition is outside the requested range. Any per-block analysis must merge with the prior chunk.
- The chunk ends after `mmCP_CE_UCODE_DATA_BASE_IDX`; additional `gc_hypdec` microcode aliases continue in the next chunk.
- Alias pairs sharing offsets are probably intentional compatibility names. Deduplicating them mechanically would break source compatibility for callers using either spelling.
- Performance-counter families have repeated low/high, select/select1, cfg/mode, and result-control naming patterns across many blocks; copy/paste or generated-code corruption would be hard to detect without comparing against the authoritative register database.
- An orphan-looking `// base address: 0x3a000` comment appears just before `gc_grtavfsdec`; interpreting whether it belongs to the preceding SDMA3 performance-select region or a generator artifact requires adjacent generator/source context.

## Unresolved Cross-Chunk References

- Prior chunk: full `CP_MES` address-block metadata and the missing `mmCP_MES_GP6_LO` value immediately before line 7449.
- Next chunk: remainder of `gc_hypdec`, including later CP hypervisor/microcode and instruction-cache register definitions.
- External generated headers: mask/shift definitions and any register-list metadata that explain field-level meanings for the offsets in this chunk.
