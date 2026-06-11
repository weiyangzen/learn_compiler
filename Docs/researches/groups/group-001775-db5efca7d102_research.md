## `sources/bpf-next/drivers/gpu/drm/radeon/cik.h`
- Private CIK-facing header that exposes a small control surface for Sea Islands support inside the Radeon driver: RLC safe-mode entry/exit, MC microcode loading, clock-gating updates, CP PG table init, CSB extraction, and SDMA lifecycle hooks.
- Important symbols are function prototypes only: `cik_enter_rlc_safe_mode`, `cik_exit_rlc_safe_mode`, `ci_mc_load_microcode`, `cik_update_cg`, `cik_gpu_check_soft_reset`, `cik_init_cp_pg_table`, `cik_get_csb_size`, `cik_get_csb_buffer`, `cik_sdma_resume`, `cik_sdma_enable`, `cik_sdma_fini`.
- Dependency surface is intentionally narrow: only a forward declaration of `struct radeon_device`; integer and `bool` types must come from includers.
- Integration role is as the cross-file contract between generic Radeon code and CIK-specific implementation units such as SDMA, microcode, reset, and power-management code.
- Risk: the header does not encode call ordering or state preconditions; correctness depends on callers knowing when engines must be halted, when microcode is loaded, and when safe mode is required.
- Study note: use this as the entry map for CIK support, then locate definitions to understand which subsystems are actually implemented versus only declared.

## `sources/bpf-next/drivers/gpu/drm/radeon/cik_blit_shaders.h`
- Defines a baked default register-state image for CIK blit operations, not shader source despite the filename; it is a packed command/register payload used to initialize graphics state for simple blits.
- `cik_default_state[]` contains literal packet headers plus register values for DB, PA_SC, VGT, CB, and related pipeline blocks; comments annotate the intended register names.
- `cik_default_size` is derived with `ARRAY_SIZE`, so includers can emit the full table without separately hardcoding its length.
- Dependency is purely compile-time: requires `u32` and `ARRAY_SIZE` from prior headers and assumes consumers know how to interpret packet headers like `0xc0066900`.
- Integration role is likely command submission/bootstrap for copy or clear paths that need a known-good minimal rendering state on CIK hardware.
- Risk: the table is opaque and hardware-specific; mistakes in literal values, packet layout, or register ordering are difficult to audit and can silently corrupt GPU state.
- Study note: compare this table with clearstate tables and `PACKET3_SET_CONTEXT_REG` conventions in register headers to understand whether values are raw PM4 payloads or a driver-private encoding.

## `sources/bpf-next/drivers/gpu/drm/radeon/cik_reg.h`
- Register-definition header for a narrower subset of CIK hardware blocks, focused on display surfaces/cursors, SDMA queue/watchpoint support, and selected debug/control registers.
- Important definitions include framebuffer format programming (`CIK_GRPH_*`), cursor control/addressing (`CIK_CUR_*`), SDMA RLC ring registers (`SDMA0_RLC0_*`), address-watch enums, and `union TCP_WATCH_CNTL_BITS` for watchpoint control bitfield access.
- Dependencies include fixed-width integer types for the union and whatever generic MMIO helpers consume these offsets/macros; this file supplies constants, not accessors.
- Integration role is to centralize low-level ABI between driver code and the hardware register map, especially for display programming and SDMA/debug tooling.
- Risk: bitfield union layout is compiler- and endianness-sensitive in principle, so the `TCP_WATCH_CNTL_BITS` view is more fragile than plain mask/shift macros; the rest of the file also embeds many magic numeric encodings.
- Study note: this header overlaps conceptually with `cikd.h` but is much smaller and more specialized; track which source files include which header to infer ownership boundaries.

## `sources/bpf-next/drivers/gpu/drm/radeon/cik_sdma.c`
- Implements CIK system-DMA engine support: ring pointer management, IB submission, fences/semaphores, engine halt/resume, microcode loading, VRAM copy acceleration, ring/IB self-tests, lockup detection, and VM page-table updates via SDMA packets.
- Core functions are `cik_sdma_get_rptr/get_wptr/set_wptr`, `cik_sdma_ring_ib_execute`, `cik_sdma_fence_ring_emit`, `cik_sdma_enable`, `cik_sdma_resume/fini`, `cik_copy_dma`, `cik_sdma_ring_test`, `cik_sdma_ib_test`, `cik_sdma_vm_*`, and `cik_dma_vm_flush`.
- Dependencies are extensive but visible: `radeon.h` structures/helpers, firmware parsing via `radeon_ucode.h`, ASIC metadata via `radeon_asic.h`, trace/logging, CIK declarations from `cik.h`, and register/opcode macros from `cikd.h`. It also relies on `RREG32/WREG32`, writeback buffers, fence/sync APIs, and Linux firmware endian helpers.
- Integration role is the executable backend for asynchronous DMA on CIK: it wires the generic ring/fence/VM subsystems to CIK-specific packet formats and register programming.
- Notable configuration/protocol details include 8-DW IB alignment, 32-byte IB base alignment, 0x1fffff copy chunking, optional writeback-backed RPTR reads, and special handling for new versus legacy SDMA firmware formats.
- Risks are visible in the implementation: compute SDMA queue support is stubbed out (`cik_sdma_rlc_stop/resume` are `XXX todo`), suspend/shutdown uses a “big hammer” SDMA soft reset workaround, the code is packed with hardware magic constants, and VM helpers depend on exact packet sizing/alignment.
- Study note: the VM update helpers are a good entry point for understanding how the driver uses SDMA beyond memcpy; the microcode loader shows the firmware ABI split between old raw blobs and structured headers.

## `sources/bpf-next/drivers/gpu/drm/radeon/cikd.h`
- Large primary register/opcode definition header for CIK/CI/KV-class GPUs, spanning power management, PCIe, VM, interrupt handling, graphics pipeline state, PM4 packet encoding, SDMA packet encoding, and multimedia blocks.
- Important symbols include golden config constants, thousands of MMIO register offsets and bit masks, PM4 helpers (`PACKET0`, `PACKET3`, packet opcodes), SDMA packet helpers (`SDMA_PACKET`, `SDMA_OPCODE_*`), VM register definitions, reset bits, and ring/queue register layouts.
- Dependency model is pure macro export: it expects includers to use the constants with generic register-access helpers and driver data structures; this file itself contains no logic.
- Integration role is foundational ABI documentation-in-code: most CIK implementation files will depend on this header to build legal command streams and program blocks consistently.
- Risks are scale and duplication: the file is huge, hardware-family-specific, contains duplicate `CP_MEC_CNTL` definitions, and mixes multiple domains, which increases maintenance cost and the chance of stale or inconsistent constants.
- Study note: treat this as the authoritative dictionary for packet fields and registers referenced from implementation files like `cik_sdma.c`; the PM4 and SDMA opcode sections near the end are especially valuable for command-stream analysis.

## `sources/bpf-next/drivers/gpu/drm/radeon/clearstate_cayman.h`
- Encodes Cayman-family default “clear state” register images as static tables grouped into logical sections and extents, rather than executable code.
- Key data structures are `SECT_CONTEXT_def_*`, `SECT_CLEAR_def_1`, `SECT_CTRLCONST_def_1`, and the descriptor arrays `SECT_CONTEXT_defs`, `SECT_CLEAR_defs`, `SECT_CTRLCONST_defs`, finally aggregated in `cayman_cs_data`.
- Dependency is `clearstate_defs.h`, which provides `enum section_id`, `struct cs_extent_def`, and `struct cs_section_def`; comments document the intended register names for each slot.
- Integration role is likely command-stream validation or state initialization support, where the driver needs canonical per-register defaults and valid ranges for the Cayman ASIC family.
- Risk: the tables are sparse and HOLE-heavy, so consumers must interpret `reg_index`/`reg_count` correctly; a wrong offset or omitted HOLE handling would misalign every following register.
- Study note: compare this with `clearstate_ci.h` and `clearstate_evergreen.h` to see how register layout and defaults changed across generations while reusing the same descriptor format.

## `sources/bpf-next/drivers/gpu/drm/radeon/clearstate_ci.h`
- Provides CI-family clear-state data in the same descriptor-driven format as Cayman/Evergreen, but with CI-specific register spans, default values, and extent boundaries.
- Important symbols are `ci_SECT_CONTEXT_def_1` through `_7`, `ci_SECT_CONTEXT_defs`, and `ci_cs_data`; unlike Cayman/Evergreen, only `SECT_CONTEXT` is exposed here.
- Dependency is `clearstate_defs.h`; the arrays use `unsigned int` rather than `u32`, matching the descriptor type but differing stylistically from sibling files.
- Integration role is per-ASIC default-state metadata for CI command/state handling, probably consumed where driver code must know valid/reset values for context registers.
- Risks include massive literal tables, many HOLE placeholders, and subtle generation-specific defaults such as `PA_CL_CLIP_CNTL`, `PA_SU_SC_MODE_CNTL`, and streamout/color-surface layout differences that are easy to regress if copied between families.
- Study note: this file is a good diff target against `clearstate_cayman.h` to isolate architectural changes specific to CI/Sea Islands state programming.

## `sources/bpf-next/drivers/gpu/drm/radeon/clearstate_defs.h`
- Minimal shared schema header for all clearstate tables.
- Defines `enum section_id` with `SECT_NONE`, `SECT_CONTEXT`, `SECT_CLEAR`, and `SECT_CTRLCONST`; `struct cs_extent_def` pairs a register extent pointer with start index and count; `struct cs_section_def` maps an extent list to a section id.
- Dependency footprint is trivial and self-contained; all clearstate family headers include this file.
- Integration role is to normalize how ASIC-specific clearstate blobs are described so generic code can iterate sections/extents without knowing family-specific table names.
- Risk: there is no explicit type-width abstraction beyond `unsigned int`, so consumers assume register table entries and indices fit host `unsigned int`.
- Study note: understand this file first before reading any `clearstate_*` table, since it explains the meaning of the trailing descriptor arrays.

## `sources/bpf-next/drivers/gpu/drm/radeon/clearstate_evergreen.h`
- Encodes Evergreen-family default clear-state tables and section descriptors, structurally similar to Cayman but with Evergreen register coverage and defaults.
- Main symbols are `SECT_CONTEXT_def_1` through `_7`, `SECT_CLEAR_def_1`, `SECT_CTRLCONST_def_1`, and the assembled descriptor arrays `SECT_CONTEXT_defs`, `SECT_CLEAR_defs`, `SECT_CTRLCONST_defs`, ending in `evergreen_cs_data`.
- Dependencies are implicit `u32` typing plus the descriptor structs/enums; unlike Cayman, this file as shown does not explicitly include `clearstate_defs.h`, so inclusion order matters.
- Integration role is family-specific state metadata for Evergreen command/state management, especially around context register reset values, clear sections, and control constants.
- Risks are the same table-driven ones seen elsewhere, plus inclusion fragility because the file relies on external type/struct definitions being available before parsing.
- Study note: Evergreen and Cayman expose the same three section categories, which suggests a stable consumer API even as the actual register maps evolve.
