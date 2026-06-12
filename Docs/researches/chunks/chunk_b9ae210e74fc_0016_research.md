# Chunk Research: chunk_b9ae210e74fc_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 37643-40032

## Scope

This chunk is a generated slice of the GC 12.1.0 register shift/mask header. It contains only preprocessor constants for hardware register bitfields: 2,169 `#define` lines in this range, split into 1,084 `__SHIFT` symbols and 1,085 `_MASK` symbols. There are no functions, structs, enums, storage definitions, includes, or executable C statements in the chunk.

The line range starts in the middle of the `PA_SU_PERFCOUNTER2_SELECT` register definition, so the opening `__SHIFT` fields for that register live in the previous chunk while this chunk begins with its remaining masks. It ends at the start of `GFX_ICG_TCP_CTRL`, exposing only the first three `SOFT_OVERRIDE_*__SHIFT` definitions while the rest of that register's fields continue in the next chunk.

The visible register surface is mostly performance-monitor selection/control state for graphics blocks, shader thread trace configuration/status, and graphics clock-gating override controls under `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pwrdec`.

## APIs And Macro Surface

The public interface in this chunk is the generated macro naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset of a field inside a 32-bit MMIO register.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned field mask, usually with an `L` suffix.
- Consumers are expected to combine these macros with matching register address macros from the GC 12.1.0 offset header and AMD's register helper macros.

Major visible API families:

- PA/SPI/PC/SQ/SQG/SX/TA/TD/TCP/GL1/CB/DB/RMI/PA_PH/UTCL1/WGS performance counters. These include repeated `*_PERFCOUNTER<N>_SELECT` and `*_SELECT1` layouts using fields such as `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `CNTR_MODE`, `SPM_MODE`, `COUNTER_MODE*`, and `PERF_MODE*`.
- `SPI_PERFCOUNTER_BINS`, which defines four min/max performance-counter bin windows: `BIN0_MIN/MAX` through `BIN3_MIN/MAX`.
- SQ and SQG performance-counter controls. `SQG_PERFCOUNTER_CTRL` and `SQ_PERFCOUNTER_CTRL` expose shader-stage enables (`PS_EN`, `GS_EN`, `HS_EN`, `CS_EN`) and per-pipe disable bits. `SQG_PERFCOUNTER_CTRL2` and `SQ_PERFCOUNTER_CTRL2` expose `FORCE_EN` and `VMID_EN`, while `SQG_PERF_SAMPLE_FINISH` exposes a `STATUS` field.
- SQ thread trace registers. The chunk defines buffer size/base fields for two trace buffers, trace control fields, SIMD/WGP/SA/wave-type masks, token inclusion/exclusion masks, write pointer fields, halt/poweroff handshake fields, status/error/owner fields, draw/marker/drop counters, and finish-done debug fields.
- Filter and counter-control registers for CB/DB/RMI. `CB_PERFCOUNTER_FILTER` provides operation, format, clear, MRT, sample-count, and fragment-count filter selectors/enables. `RMI_PERF_COUNTER_CNTL` provides transaction/event/TC enable selection, window masks, CID/VMID filters, burst-length threshold, soft reset, and SPM selection.
- GL1 cache-family performance counters. `GL1C`, `GL1XC`, `GL1A`, and `GL1XA` each expose repeated performance counter select/select1 layouts.
- Graphics power/clock-gating controls in the pwrdec address block. These include `GFX_ICG_SPI_*`, `CGTX_SPI_DEBUG_CLK_CTRL`, `GFX_ICG_PC_CLK_CTRL`, `GFX_ICG_BCI_CTRL`, `CGTT_VGT_CLK_CTRL`, `CGTT_GS_NGG_CLK_CTRL`, `CGTT_PA_CLK_CTRL`, `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, `SQ_CLK_CTRL`, `ICG_SQ_CLK_CTRL`, `ICG_SP_CLK_CTRL`, `GFX_ICG_SX_CLK_CTRL0` through `4`, `GFX_ICG_TA_CTRL`, `GFX_ICG_TD_CTRL`, `DB_CGTT_CLK_CTRL_0`, `GFX_ICG_CB_CTRL`, `GFX_ICG_RMI_CTRL`, `GFX_ICG_SE_CAC_CLK_CTRL`, and `CGTT_PH_CLK_CTRL0` through `3`.

## Control Flow

There is no software control flow in this header chunk. It contributes compile-time constants that become meaningful when driver code programs or decodes GC 12.1.0 MMIO registers.

The hardware-side flows implied by the field names include:

- Performance-counter setup: select events for multiple GPU blocks, select counter modes, select performance modes, optionally enable streaming/perf modes, apply VMID/CID/window filters, and restrict counters to shader stages or command processor pipes.
- Performance sampling and read synchronization: `POLL_BEFORE_PERF_READ`, `SQG_PERF_SAMPLE_FINISH__STATUS`, and force/VMID enable fields indicate that consumers may need to sequence counter selection, sampling, polling, and readback outside this header.
- SQ thread trace capture: program buffer base/size registers, choose trace modes and flush behavior, filter lanes/wave types/tokens/register events, observe write pointers and buffer-full/error status, and coordinate halt or poweroff restore handshakes.
- Clock-gating override programming: pwrdec control registers expose on-delay/off-hysteresis fields, clock-group override bits, per-subunit soft overrides, debug/perf enable bits, and global or register overrides for SPI, PC, BCI, VGT, GS/NGG, PA, SQ/SQG, SX, TA, TD, DB, CB, RMI, SE CAC, and PH clock domains.

Actual ordering, locking, register access, polling loops, and legal values are outside this chunk. This file only supplies the bit positions used by those flows.

## State And Data Effects

The chunk itself has no mutable software state and performs no I/O. Its constants describe hardware register state that external consumers may read or write.

State described by the visible macros includes:

- Performance-monitor selector state across many graphics pipeline blocks: event IDs, paired event selectors, counter modes, performance modes, SPM modes, counter filtering, VMID/CID filtering, and soft-reset bits.
- SQ and SQG perfmon enable state for shader stages and command processor pipe participation.
- SQ thread trace runtime state: buffer addresses/sizes, control mode, interrupt/flush/stall settings, lane and token filters, write pointer and buffer ID, CGCG/poweroff halt handshake, finish/error/busy/owner VMID status, buffer-full and issue status, and several 32-bit draw/marker/drop counters.
- Clock-gating and power-management override state in the pwrdec block: delay/hysteresis timing, group overrides, register/global overrides, soft stall overrides, debug/perf enables, forced WGP-on masks for shader ALU/TEX/LDS, and fine-grained functional clock overrides for SQ/SX/TA/TD/DB/CB/RMI/PH paths.

Several field names imply side-effect-sensitive writes even though the header does not encode access semantics: `PERF_SOFT_RESET`, `FORCE_EN`, `FORCE_WGP_ON_*`, `ENTER_CGCG`, `ENTER_POWEROFF`, `REG_OVERRIDE`, `SOFT_OVERRIDE*`, `DBG_ENABLE`, `PERF_ENABLE`, `POLL_BEFORE_PERF_READ`, and full-width override masks.

## Dependencies

- The matching offset/address definitions for these masks should be in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h` or another generated GC 12.1.0 offset header. This chunk has fields but no register addresses.
- Runtime consumers depend on AMD register helper conventions that paste register and field names into `__SHIFT` and `_MASK` macro names. Macro spelling, capitalization, and double-underscore separators are part of the API.
- The semantic source of truth is AMD's generated ASIC register database or hardware documentation. This header gives bit positions and masks but not reset values, access permissions, enumerated field values, write-one-to-clear behavior, reserved-bit rules, or programming sequences.
- The chunk is tied to GC 12.1.0 graphics block naming. Similar register families exist in other ASIC generations, but reusing these symbols with a different generation's offset table would be unsafe.
- Performance-monitor consumers also depend on separate event ID definitions or documentation that map `PERF_SEL*` numeric values to hardware events. Those event tables are not visible in this chunk.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong shift or mask can silently program the wrong hardware bits while still compiling cleanly.
- Shift/mask pairing is deliberately split by chunk boundaries here: this range has one more mask than shift because it begins with the tail of `PA_SU_PERFCOUNTER2_SELECT`, and it ends with shift-only `GFX_ICG_TCP_CTRL` fields whose masks continue later. A whole-file merge must not treat the local count mismatch as a header error.
- Repeated performance-counter layouts are similar but not identical. Some blocks expose full `PERF_SEL/PERF_SEL1/CNTR_MODE/PERF_MODE*` fields, some expose only `PERF_SEL/PERF_MODE`, SQ/SQG use `SPM_MODE`, and UTCL1/WGS use `COUNTER_MODE*` or `CNTR_MODE*` naming. Consumers must use exact register-specific fields.
- Several masks use high bits such as `0x80000000L` or full-width masks such as `0xFFFFFFFFL`. Register helper code should preserve unsigned-width behavior and avoid signed-integer assumptions.
- Clock-gating override fields can disable normal power-management behavior or force clocks on. Incorrect writes can affect power, performance, debug visibility, or stability.
- Thread trace buffer and status fields are capture-path sensitive. Incorrect base/size/mode/mask values can cause lost packets, write errors, incomplete traces, or tracing the wrong VMID/SIMD/WGP subset.
- The generated spelling `DEPRICATED_RBIU_INPUT_OVERRIDE` appears in `CGTT_VGT_CLK_CTRL`; even if misspelled semantically, the macro token is part of the generated ABI and should not be corrected locally without regenerating all dependent headers/consumers.
- `RESERVED` fields are present in several clock-control registers. Their masks document bit coverage but do not imply that arbitrary writes to reserved bits are safe.

## Unresolved Cross-Chunk References

- Lines before 37643 contain the beginning of `PA_SU_PERFCOUNTER2_SELECT`, including its `__SHIFT` definitions and possibly prior PA SU performance-counter registers. This chunk starts with only the remaining masks for that register.
- Lines after 40032 continue `GFX_ICG_TCP_CTRL`, starting with `SOFT_OVERRIDE_3__SHIFT` and later masks. The complete TCP clock-gating override register cannot be summarized from this chunk alone.
- The same source file is chunked into 18 parts. Neighboring chunk 15 covers lines 34998-37642, and chunk 17 covers lines 40033-42388 according to `Docs/researches/chunk_manifest.tsv`.
- Absolute register addresses, base indexes, and per-instance mapping must be resolved from the GC 12.1.0 offset/header tables outside this chunk.
- Runtime code that programs performance counters, SPM, SQ thread trace, RMI filters, or graphics clock-gating controls is not present here. Sequencing, synchronization, access type, reset defaults, legal event IDs, and reserved-bit requirements remain unresolved from this chunk alone.
