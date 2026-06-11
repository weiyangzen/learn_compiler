## `sources/bpf-next/drivers/gpu/drm/radeon/si.c`
Purpose: primary Southern Islands (`si`) Radeon ASIC implementation. This file owns chip-family-specific bring-up, firmware loading, MC/GART/VM setup, command processor and DMA startup, interrupt handling, power/clock gating, reset logic, display watermarks, tiling tables, and suspend/resume lifecycle.

Important symbols/configuration:
- `MODULE_FIRMWARE(...)` declares required firmware blobs for Tahiti/Pitcairn/Verde/Oland/Hainan, including old/new naming and special cases like `si58_mc.bin` and `banks_k_2_smc.bin`.
- Large static register tables drive hardware programming:
  - `*_golden_registers`, `*_golden_rlc_registers`, `*_mgcg_cgcg_init`, `verde_pg_init` for per-ASIC golden settings and CG/PG defaults.
  - `*_io_mc_regs` for legacy MC microcode IO debug register programming.
  - `verde_rlc_save_restore_register_list` for RLC save/restore state.
- `si_init_golden_registers()` selects those sequences by `rdev->family` and pushes them through `radeon_program_register_sequence`.
- Firmware path split is central:
  - `si_init_microcode()` loads PFP/ME/CE/RLC/MC/SMC blobs, validates “new” firmware headers with `radeon_ucode_validate()`, and rejects mixed old/new sets.
  - `si_mc_load_microcode()`, `si_cp_load_microcode()`, `si_rlc_resume()` each have separate old/new blob parsing paths (`__be32` legacy vs structured `__le32` header-based layout).
- Display bandwidth/watermark logic is fully local:
  - `dce6_*` helpers compute DRAM/display bandwidth, latency watermark, and line-buffer feasibility from mode timing and clock state.
  - `dce6_bandwidth_update()` applies line-buffer partitioning and per-CRTC watermark programming.
- GPU topology/tiling setup:
  - `si_tiling_mode_table_init()` builds GB tile mode entries based on family and `mem_row_size_in_kb`.
  - `si_setup_rb()` and `si_setup_spi()` derive enabled RB/CU masks from hardware disable registers.
  - `si_gpu_init()` fills `rdev->config.si.*`, programs `GB_ADDR_CONFIG`, DMA/UVD/HDP tiling config, FIFO sizes, and active CU counts.
- VM and ring safety:
  - `si_ib_parse()` rejects packet0 and dispatches PM4 validation through `si_vm_packet3_*_check()`.
  - `si_vm_reg_valid()` whitelists which registers indirect buffers may access.
  - `si_vm_flush()` emits PM4 to switch page tables and invalidate VM contexts.
- Lifecycle entrypoints:
  - `si_init()`, `si_startup()`, `si_resume()`, `si_suspend()`, `si_fini()`.
  - `si_asic_reset()` chooses soft reset or PCI config reset via `si_gpu_check_soft_reset()` and `si_gpu_pci_config_reset()`.

Dependencies/integration role:
- Depends heavily on Radeon core helpers/macros from `radeon.h`, `radeon_asic.h`, `r600.h`, `evergreen.h`, `sid.h`, plus DRM/KMS and Linux firmware/PCI infrastructure.
- Integrates auxiliary engines exposed elsewhere: UVD (`uvd_v*`), VCE (`vce_v1_0_*`), RLC helpers (`sumo_rlc_*`), audio (`radeon_audio_*`), PM/DPM (`radeon_pm_*`, `radeon_dpm_*`), IRQ KMS layer, fence/ring/IB/VM managers.
- Includes `si_blit_shaders.h` for `si_default_state`, used by `si_cp_start()` to preload clear context state.
- Acts as the hub that sequences lower-level blocks: MC before GART, GART before GPU init, RLC/IRQ/rings before CP/DMA/UVD/VCE resume.

Risks:
- Firmware handling is fragile: success requires consistent blob family, correct size/header format, and no partial migration between old/new firmware naming/layouts.
- Many tables are raw magic numbers; incorrect edits can silently break specific ASIC revisions or power states.
- Reset and CG/PG ordering matters. Functions such as `si_gpu_soft_reset()`, `si_rlc_stop()`, `si_update_cg()`, and `si_init_pg()` assume specific disable/enable sequences.
- VM parser security boundary is manual and whitelist-based; mistakes in `si_vm_reg_valid()` or packet checks could expose unsafe register access from IBs.
- Some logic branches on PCI revision/device IDs and memory configuration registers; regression testing needs exact hardware coverage.

Study notes:
- Read in this order: `si_init()` -> `si_startup()` -> `si_gpu_init()`/`si_mc_program()`/`si_cp_resume()` to understand boot flow.
- For firmware, trace `si_init_microcode()` first, then per-engine loaders.
- For display behavior, follow `dce6_bandwidth_update()` and the `dce6_*` math helpers as one subsystem.
- For recovery/debug, focus on `si_gpu_check_soft_reset()`, `si_irq_process()`, and `si_vm_decode_fault()`.

## `sources/bpf-next/drivers/gpu/drm/radeon/si.h`
Purpose: minimal private header exporting SI-specific helpers used across translation units.

Important symbols/configuration:
- Declares only cross-file SI entrypoints:
  - `si_mc_load_microcode`
  - `si_gpu_check_soft_reset`
  - `si_vram_gtt_location`
  - `si_rlc_reset`
  - `si_init_uvd_internal_cg`
  - `si_get_csb_size`
  - `si_get_csb_buffer`

Dependencies/integration role:
- Forward-declares `struct radeon_device` and `struct radeon_mc`, keeping include weight low.
- Shared by `si.c` and `si_dma.c`; visible usage in the prompt includes DMA lockup detection via `si_gpu_check_soft_reset()`.

Risks:
- Very small API surface means omissions can force unrelated files to include `si.c` internals indirectly elsewhere.
- No comments describing call-order or preconditions; users of these declarations must know SI lifecycle expectations from implementation.

Study notes:
- Treat this as the public subset of SI internals. The declared functions mark the parts intentionally reused outside `si.c`.

## `sources/bpf-next/drivers/gpu/drm/radeon/si_blit_shaders.h`
Purpose: embeds the default PM4 clear-state packet stream for SI graphics rings.

Important symbols/configuration:
- `si_default_state[]` is not shader code despite filename; it is a prebuilt sequence of `PACKET3_SET_CONTEXT_REG`-style dwords and register payloads that initialize DB/PA/VGT/CB state, scissors, viewport bounds, blending defaults, AA mask, and similar context registers.
- `si_default_size` is `ARRAY_SIZE(si_default_state)`.

Dependencies/integration role:
- Included by `si.c`.
- Consumed directly in `si_cp_start()`, where the driver emits a preamble, writes this array into the graphics ring, ends the preamble, then issues `PACKET3_CLEAR_STATE`.
- This array effectively defines the driver’s baseline graphics context after CP startup.

Risks:
- Packet stream is positional and opaque; a single dword change can desynchronize subsequent packets/register writes.
- Register comments help, but there is no generated metadata or validation in this header.
- Because this is ring-emitted state, bugs may appear as rendering corruption rather than immediate init failures.

Study notes:
- Read together with `si_cp_start()`. The header only makes sense in the context of preamble emission and clear-state setup.
- Useful mental model: this file is a baked hardware state image, not procedural logic.

## `sources/bpf-next/drivers/gpu/drm/radeon/si_dma.c`
Purpose: SI-specific DMA engine helpers, mainly for VM page-table updates, DMA-based copies, and DMA lockup detection.

Important symbols/configuration:
- `si_dma_is_lockup()` maps a ring index to `RADEON_RESET_DMA` or `RADEON_RESET_DMA1` using `si_gpu_check_soft_reset()`.
- VM update helpers build DMA IB packets directly:
  - `si_dma_vm_copy_pages()` copies PTEs from a source buffer.
  - `si_dma_vm_write_pages()` writes per-entry values, handling system pages through `radeon_vm_map_gart()`.
  - `si_dma_vm_set_pages()` emits physically contiguous VRAM-oriented PTE/PDE programming packets.
  - All three chunk work to hardware limits (`0xFFFF8`, `0xFFFFE`).
- `si_dma_vm_flush()` invalidates a VM context by SRBM writes through the DMA ring, then polls `VM_INVALIDATE_REQUEST`.
- `si_copy_dma()` is the high-level BO/page mover:
  - acquires a DMA ring,
  - syncs against a reservation object,
  - emits one or more `DMA_PACKET_COPY` commands,
  - emits a fence and commits.

Dependencies/integration role:
- Includes `radeon.h`, `radeon_asic.h`, `radeon_trace.h`, `si.h`, `sid.h`.
- Depends on generic ring/fence/sync/VM helpers from Radeon core; this file only supplies SI packet encodings and sequencing.
- Complements `si.c`: `si.c` brings DMA rings up and routes IRQ/reset handling, while `si_dma.c` provides operational DMA workloads.

Risks:
- Page-table writers assume callers pass correct `flags`, alignment, and address class; misuse can corrupt VM mappings.
- Chunking limits are hardware-specific and manually encoded; off-by-one errors here would damage IB formation.
- `si_dma_vm_flush()` only writes VM invalidation registers and polls; ordering with other engines depends on broader ring/fence discipline outside this file.

Study notes:
- Best read alongside the VM code in `si.c`: `si_vm_flush()` shows the PM4 path, while this file shows the SDMA path for the same conceptual operation.
- `si_copy_dma()` is the clearest end-to-end example of how the SI DMA ring is used in normal buffer movement.
