## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_receiver_2400_defs.h`
Hardware ABI header for the CSI-2 receiver/backend block: register indices, port offsets, field widths, IRQ bit numbers/cause strings, compression scheme packing, RAW16/18 controls, and backend streaming word layout. It depends on `css_receiver_2400_common_defs.h` for shared widths and is consumed by receiver/input-system code; study it as the canonical register map, with care around bitfield math and write semantics because these macros are ABI-critical and easy to misuse.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_trace.h`
Defines the trace buffer wire format (`trace_item_t`, `trace_header_t`), fixed memory carve-up, command protocol, and pack/unpack macros for major/minor/value/tid encoded tracepoints. Dependencies are `type_support.h`, `sh_css_internal.h`, and `offsetof`; notable risks are that all `TRACE_ENABLE_*` flags are `0` here, `FIELD_MASK(width)` is shift-based, and `FIELD_FORMAT_MASK` appears derived from `FIELD_MAJOR_W_FMT_WIDTH` instead of `FIELD_FORMAT_WIDTH`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/dma_v2_defs.h`
Pure DMA v2 protocol description: command-word layout, fast-block layout, parameter IDs, command IDs, slave address selectors, FSM debug group indices, and device-interface info selectors. It is the low-level source for the higher DMA wrappers; study it with `dma_global.h`/`dma_local.h`, and note the register-selection contract is fragile enough that any missing or mismatched selector macro becomes a functional bug.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/gdc_v2_defs.h`
Defines the GDC v2 token protocol, LUT sizing, interpolation coefficient encoding, register IDs, supported modes, and coordinate/dimension limits. It underpins GDC host/SP programming; study the packed-token comments closely, because LUT coefficient sign handling and bit-width assumptions are subtle and directly affect geometric correction correctness.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/gp_timer_defs.h`
Register-index formulas for the GP timer block plus count-type constants (`HIGH`, `LOW`, `POSEDGE`, `NEGEDGE`). Integration is via `gp_timer_local.h` and host timer code; the main study point is the chained index arithmetic, which is compact but easy to misuse if `timers`/`irqs` counts are wrong.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/gpio_block_defs.h`
Minimal GPIO block register map for output-enable/select/data-output registers. It is a tiny ABI header used by higher GPIO wrappers; risk is mostly omission, since only a narrow writable subset is visible here.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/debug_global.h`
Shared debug-ring layout for DMEM and DDR, including offsets, buffer size/mask, buffer modes, and the `debug_data_s`/`debug_data_ddr_s` structs. It depends on `type_support.h` and `HIVE_ISP_DDR_WORD_BYTES`; study the ring-buffer invariants because host-side dequeue/sync code assumes power-of-two sizing and layout compatibility.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/dma_global.h`
Higher-level DMA API surface over v2 defs: connection/extension enums, command packing macros, command classification bits, helper send/config macros, and channel-config structs. It ties `hive_isp_css_defs.h` connection IDs to DMA hardware and is heavily macro-driven; the main risks are side-effect-prone multi-statement macros and the narrow `u8` fields in config structs despite wider hardware parameter fields.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/event_fifo_global.h`
Placeholder global header for the event FIFO subsystem with no exported data beyond the include guard. Its role is mainly interface symmetry; there is no visible behavior here to study.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/fifo_monitor_global.h`
Defines the stream-switch selector values and documents a historical naming mismatch between “SP” and “ISP” routing. Integration is through FIFO monitor state code and GP-device switch registers; the main risk is semantic confusion because `ISP=0`, `SP=1`, `NONE=2` contradict older comments.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/gdc_global.h`
Shared GDC parameter-memory contract: packed parameter indices, fragment count, coordinate scaling constants, channel/bpp enums, and the scale/warp parameter structs. It bridges generic GDC code and system-specific register programming; study it together with `gdc_v2_defs.h`, especially the packed `params[]` ABI and internal-vs-external precision split.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/gp_device_global.h`
Central GP-device MMIO map for IRQ request, stream-switch control, input-switch LUTs, and sync-generator/input-selector registers. Many host modules depend on these absolute offsets, so this file is effectively shared hardware ABI; the risk is total if any address drifts, because there is no validation layer here.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/gp_timer_global.h`
Project-local GP timer policy: aliases count-type values, selects timer `3`, and binds it to `HIVE_GP_TIMER_SP_DMEM_ERROR_IRQ`. It depends on `hive_isp_css_defs.h` and is more configuration than logic; study it as a hardcoded platform choice rather than a generic timer API.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/gpio_global.h`
Exports the CSS-visible GPIO policy constant `HIVE_GPIO_STROBE_TRIGGER_PIN` and reuses the block defs. It is a board/system integration hook; the only visible risk is hardcoding pin `2` without runtime negotiation.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/hmem_global.h`
Defines histogram-memory sizing and typing from ISP histogram parameters, including `HMEM_SIZE`, per-component unit sizing, and `hmem_data_t`. It depends on `isp.h`; study it as a thin translation layer from ISP histogram hardware constants into host-visible sizes, with the usual overflow caveat around `BIT(HMEM_RANGE_LOG2)` style macros.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/debug.c`
Implements debug buffer initialization for SP DMEM and DDR-backed rings plus a mode setter that writes SP DMEM state. It depends on `hmm`, `sp`, and inline/private debug helpers; key study notes are that local head/tail are reset independently of remote contents and `debug_buffer_setmode()` only targets the SP-side DMEM buffer.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/debug_local.h`
Thin host-local bridge that just includes `debug_global.h`. Its role is interface layering, not behavior.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/debug_private.h`
Inline host helpers for debug ring synchronization and dequeue across SP DMEM, ISP DMEM, and DDR. It depends on `sp.h`, `isp.h`, `hmm`, and the shared ring layout; the main risks are lack of locking, trust in remote `tail`, and wraparound logic that assumes the producer respects the fixed-size ring contract.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/dma.c`
Single exported helper that programs DMA max burst size by writing the device-interface info register as `max_burst_size - 1`. It sits above raw MMIO access and below policy code; study note is that the minus-one encoding is hardware-specific and silently invalid for `0`, hence the explicit assert.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/dma_local.h`
Host-local DMA address-selection layer that aliases v2 constants and computes channel/group/device register indices. It is the bridge from logical DMA concepts to MMIO indices; the strongest visible risk is dependency on selector macros not shown here, including `_DMA_V2_SEL_RESET`, which must exist elsewhere for `DMA_RST_REG_IDX` to be valid.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/dma_private.h`
Raw DMA register load/store wrappers using `DMA_BASE[]` and `ia_css_device_*` accessors. It is straightforward transport code; study note is that bounds checking stops at `ID` and base validity, not register range validity.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/event_fifo.c`
Stub translation unit that pulls in the event FIFO API implementation via inline/private headers. There is no standalone logic here; its role is linkage organization.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/event_fifo_local.h`
Defines event endpoint IDs plus hardcoded source/sink/query addresses for SP, ISP, and STR2MIPI event FIFOs. It is the concrete hardware map behind event send/receive helpers; study it with the private API and note that unsupported paths are encoded as all-ones sentinel addresses.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/event_fifo_private.h`
Implements event wait, conditional wait, token receive/send, and pending/can-send queries via MMIO FIFO accesses. Risks are mainly semantic: query-bit polarity is inverted (`!_hrt_get_bit`), reads/writes are blocking by hardware contract, and unsupported IDs are only caught by asserts.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/fifo_monitor.c`
Large host-side decoder from stream-monitor registers to logical channel state, plus tri-state FIFO switch inspection. It depends on `gp_device`, `hive_isp_css_defs.h` port IDs, and raw device reads; study it as a hand-maintained routing table, with high regression risk from manual port mapping and a few asymmetric channels that have no monitor on one side.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/fifo_monitor_local.h`
Defines FIFO switch/channel enums, bit offsets, mask constants, and state structs. It is the public shape of monitor snapshots; the main study note is that channel enumeration is broad and partly historical, including commented uncertainty about omitted IRQ-related channels.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/fifo_monitor_private.h`
Provides raw FIFO-switch set/get and FIFO-monitor register load/store operations. It integrates GP-device switch programming with generic monitor MMIO access; risks are low-level and mostly about unchecked register semantics beyond base/address asserts.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gdc.c`
Implements host LUT programming (`gdc_lut_store`), coefficient-layout conversion for ISP-side consumption, and a unity-scale helper. The critical study point is LUT packing: two 14-bit coefficients are packed into each 32-bit word after masking, so callers must already provide correctly encoded signed coefficients.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gdc_local.h`
Thin local include wrapper for `gdc_global.h`. No behavior is present.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gdc_private.h`
Empty private wrapper over `gdc_public.h`. It exists for layering consistency rather than implementation.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gp_device.c`
Reads a full GP-device state snapshot into `gp_device_state_t`, covering sync generator, selector, TPG, counters, and reset registers. It is a readback/debug aid; study notes are the duplicated `syngen_nr_pix` assignment and the absence of any decoding of bitfields into higher-level meaning.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gp_device_local.h`
Defines local GP register offsets and the flat `gp_device_state_s` snapshot struct. It complements the absolute-address global header with local register-bank offsets; risk is mainly maintenance drift between the commented global addresses and the active local offsets.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gp_device_private.h`
Raw GP-device register load/store helpers using byte-addressed offsets with alignment asserts. This file is the transport layer for GP-device users; it differs from many other blocks by treating `reg_addr` as a byte offset, not a register index.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gp_timer.c`
Implements basic GP-timer initialization and current-value read using direct MMIO helpers. The visible policy is fixed: overall enable, per-timer enable, hardcoded signal select, `LOW` count type, then global reset `0xFF`; risks are lack of ID validation and broad reset behavior.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gp_timer_local.h`
Maps timer/global definitions into concrete register formulas parameterized by the platform’s timer/IRQ counts. It is a macro glue layer; the main study note is that all later code relies on these formulas being count-consistent.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gp_timer_private.h`
Header-only wrapper that brings in public declarations, device access, and asserts, but no extra implementation. Its purpose is structural.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gpio_private.h`
Inline raw GPIO MMIO accessors over `GPIO_BASE[]`. It is a standard low-level wrapper; the main note is continued use of legacy `OP___assert` and register-index-based addressing.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/hmem.c`
Stub host translation unit that exposes HMEM functionality via inline/private headers. No standalone logic is present.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/hmem_local.h`
Thin include wrapper over `hmem_global.h`. It is purely structural.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/hmem_private.h`
Single helper returning `HMEM_SIZE * sizeof(hmem_data_t)` after validating the HMEM ID. It is a size-query convenience layer; study note is that size is fully static and not device-specific beyond the asserted ID range.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/input_formatter.c`
Host control/readback for input formatter and stream-to-memory blocks: reset, FIFO blocking mode, switch-state readout, detailed IF state snapshots, and BIN mode state snapshots. It integrates `system_global.h`, `gp_device`, and IF register defs; key risks are the metadata-related reset workaround that skips reset for BIN-copy IFs and the fact that `if_input_switch_map` is not populated here despite being present in the state struct.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/input_formatter_local.h`
Defines IF FSM status register addresses and the host-visible switch/state/bin-state structs. It is the schema consumed by `input_formatter.c`; study notes are the detailed comment about redundant LUT/FSYNC routing and the unused-but-declared boolean switch map.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/input_formatter_private.h`
Raw IF register load/store wrappers with alignment asserts over `INPUT_FORMATTER_BASE[]`. It is standard MMIO glue with no higher-level safety beyond ID/base/address checks.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/input_system.c`
Main host-side input-system orchestration: receiver controls, GP-device and input-switch reset/config, input-buffer partitioning, configuration conflict detection, channel setup helpers, and configuration commit. This is the highest-value study file in the set; visible risks include partially supported public modes (several channel-config entrypoints feed modes later rejected), `receiver_set_compression()` writing whole compression registers without read-modify-write, deferred/approximate memory accounting for acquisition buffers, and `configuration_to_registers()` stopping short of actually programming all receiver details.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/irq.c`
Host IRQ controller logic for clear/enable/disable/query plus virtual-IRQ multiplexing across nested controllers and GP-device software IRQ raising. It is integration-critical across GP-device, IFMT, input-system, and selector interrupts; study notes are the hand-maintained nesting tables, single-level nesting assumption, and the suspicious mask construction in `irq_clear_all()` for controllers narrower than `HRT_DATA_WIDTH`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/irq_local.h`
Defines per-controller IRQ counts, offset layout for virtual IRQ numbering, and the full `enum virq_id` namespace. It is the logical interrupt routing contract used by host IRQ code; the main risk is dependence on many external bit-ID headers staying synchronized.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/irq_private.h`
Raw IRQ-controller load/store wrappers over `IRQ_BASE[]`. It is a minimal MMIO layer with only ID/base validity checks.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/isp.c`
Small host control helpers for ISP IRQ enable, ready/sleep state inspection, and wake. Integration is through `isp_private.h` register helpers; the notable study point is that `isp_start()` is currently a no-op placeholder while `isp_wake()` just sets `START` and delays one microsecond.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/isp_local.h`
Local ISP helper constants, currently just `HIVE_ISP_VMEM_MASK` derived from `ISP_VMEM_ELEMBITS`. It supports packing/unpacking logic in ISP/VMEM code.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/isp_private.h`
Comprehensive host ISP access layer: control register load/store/bit ops, DMEM block/scalar access, and `isp_2w_cat_1w()` packing. It optionally switches backend based on `HRT_MEMORY_ACCESS`; study it as the core host-to-ISP transport API, with the main risk being low-level raw access correctness rather than policy.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/mmu.c`
Tiny MMU host API for page-table base programming and TLB invalidation, including an all-MMUs invalidate loop. It depends on `mmu_device.h` helpers; no completion polling or error handling is visible.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/mmu_local.h`
Thin wrapper over `mmu_global.h`. It exists for layering only.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/sp.c`
Minimal host SP helper that conditionally enables/disables SP IRQ signaling. It mirrors the ISP pattern and relies on the SP control-bit helpers; there is no extra policy beyond the “enable then clear” sequence.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/sp_local.h`
Convenience macros for SP DMEM symbol addressing and typed loads/stores against `SP0_ID`. It is a caller-facing ergonomic layer; the main study note is that it is explicitly SP0-centric and macro-based, so it sacrifices type safety and multi-SP generality.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/sp_private.h`
Raw SP control and DMEM accessors with bit ops and scalar/block helpers. A major visible risk is that several scalar DMEM helpers ignore the validated `ID` and always use `SP0_ID` in the base-array index, which is harmless only if the platform truly has one SP.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/timed_ctrl.c`
Implements timed-controller command emission: a 5-word command packet plus SP-targeted and GPIO-targeted address wrappers. It is integration glue for deferred writes; study notes are the misspelled public function names and the lack of any queue-status/backpressure handling before writes.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/timed_ctrl_local.h`
Thin wrapper over `timed_ctrl_global.h`. No behavior is present.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/timed_ctrl_private.h`
Single raw register-store helper for the timed controller. The only visible maintenance issue is the mismatched footer comment naming `GP_DEVICE_PRIVATE` instead of timed control.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/vamem_local.h`
Thin include wrapper over `vamem_global.h`. It serves organization, not behavior.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/vmem.c`
Software shim for ISP VMEM/BAMEM vector load/store, including bit-precise wide-word pack/unpack helpers and 1D/2D transfer routines. This is another high-value study file: it encodes the host view of VMEM layout, requires vector alignment and widths divisible by `ISP_NWAY`, and carries inherent risk because the bit-manipulation paths are intricate and timing is padded with `udelay(1)` workarounds.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/vmem_local.h`
Defines VMEM element types, convenience array macros, and the VMEM transfer function prototypes. It is the public host-side shape of VMEM data, with the key assumption that elements are 16-bit scalar lanes.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/vmem_private.h`
Empty wrapper over `vmem_public.h`. It exists to preserve the public/private layering pattern.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/input_formatter_global.h`
Shared IF/global hardware definition file: switch LUT encoding helpers, IF register offsets, STR2MEM register-address translations, shared `input_formatter_cfg_s`, and reset/switch metadata externs. It is the ABI contract for both regular IF and stream-to-memory paths; study it carefully because the LUT/FSYNC encoding scheme is compact, redundant, and easy to misroute.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/irq_global.h`
Global IRQ configuration header that marks IRQ versioning, conditionally imports generated receiver IRQ types, and defines software IRQ channel mapping from GP-device bit IDs. It is a small but central naming bridge; risk comes from dependence on external generated enums and the `HAS_NO_RX` compile-time switch.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/isp_global.h`
Core ISP architectural constants: PMEM/VMEM sizing, control/scalar register numbers, state bits, sink-bit routing, and some ISP2401 BAMEM aliases. It is foundational across ISP, VMEM, and memory helpers; the study focus is that many logically different sinks share the same register index and depend entirely on the bit position constants.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/mmu_global.h`
Marks MMU version 2 and imports the MMU definition header. It is a thin identity/configuration layer.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/sp_global.h`
Core SP architectural constants: PMEM/DMEM size, control registers, state bits, icache bits, and sink routing bit positions. It plays the same role for SP that `isp_global.h` does for ISP; key study notes are the fixed `SP_DMEM_SIZE` and shared sink-register model.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/timed_ctrl_global.h`
Defines timed-controller input bit IDs for GPIOs, IRQ sources, MIPI events, and stream-monitor signaling. It is an architecture-specific bit-order contract; the risk is straightforward drift if hardware signal ordering changes.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/vamem_global.h`
Defines VAMEM interpolation step, physical/logical table sizing, table count, and `vamem_data_t`. It depends on `ISP_VAMEM_*` constants from elsewhere; study it as the host-visible interpretation of VAMEM layout rather than active logic.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/vmem_global.h`
Exports VMEM size/element-bit/alignment constants from the ISP definition and conditionally exposes `pvector`. It is a small shared identity header; the main dependency is that `isp.h` must provide the vector types/constants.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_defs.h`
Large central SoC/CSS definition file covering DDR widths, DMA connections, MMU layout, GP register indices, reset bits, IRQ bit IDs, GP timer signal IDs, streaming-monitor port numbering, and testbench constants. This is the broadest ABI surface in the subset; use it as the authoritative hardware naming map, and expect high breakage if any constant is changed because many other files hardcode against it.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/assert_support.h`
Defines compile-time assertion helpers plus runtime `assert()` mapped to `BUG()`, with legacy `OP___assert` support outside pipe generation. It is cross-cutting infrastructure; the key study note is that assertion failure is fatal kernel behavior, not a recoverable debug check.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/bitop_support.h`
Tiny macro-only bit operation helpers for set/get/clear. They are simple but macro-based, so arguments may be evaluated multiple times.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/csi_rx.h`
Top-level CSI RX API dispatcher that pulls in system/local/public/private layers depending on `__INLINE_CSI_RX__`. It is an include-architecture file rather than implementation; behavior depends heavily on the build’s include path and inline mode.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/debug.h`
Top-level debug API dispatcher defining storage-class macros and selecting public vs private inline implementation. It is the entry point for host/SP/ISP debug code; study note is that linkage and inlining behavior change materially with `__INLINE_DEBUG__`.


