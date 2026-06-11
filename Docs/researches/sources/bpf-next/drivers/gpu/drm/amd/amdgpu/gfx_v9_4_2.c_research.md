# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c

Source group: `group-001344-106786513131`
Grouped report: `Docs/researches/groups/group-001344-106786513131_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c`
- Purpose: ASIC-specific support for GFX9.4.2/Aldebaran-class hardware covering golden register init, debug trap setup, power-brake config, GPR/LDS scrub workarounds, RAS counter/status handling, and SQ watchdog timeout diagnostics.
- Important symbols/configuration:
  - Golden register tables: `golden_settings_gc_9_4_2_alde*`.
  - Cleaner/initialization shader blobs and register tables: `vgpr_init_*`, `sgpr112_*`, `sgpr96_*`, `sgpr64_*`.
  - `gfx_v9_4_2_run_shader(...)`: builds an IB, loads shader code, sets SH regs/user data, and dispatches compute work on a ring.
  - `gfx_v9_4_2_do_sgprs_init` / `gfx_v9_4_2_do_vgprs_init`: multi-dispatch scrub flows using writeback buffers plus fences.
  - `gfx_v9_4_2_do_edc_gpr_workarounds`: high-level entry point, gated on GFX RAS and skipped during reset.
  - RAS tables: `gfx_v9_4_2_edc_counter_regs[]`, `gfx_v9_4_2_ras_fields[]`, `gfx_v9_4_2_utc_blocks[]`.
  - Status/count paths: `gfx_v9_4_2_query_*` / `reset_*` for SRAM, UTC, EA, and SQ timeout state.
  - `gfx_v9_4_2_enable_watchdog_timer`: programs `SQ_TIMEOUT_CONFIG` across shader engines from global watchdog settings.
  - Exported objects: `gfx_v9_4_2_ras_ops`, `gfx_v9_4_2_ras`.
- Dependencies:
  - `amdgpu`, `amdgpu_gfx`, `amdgpu_ras`, `soc15`, register offset/mask headers.
  - IB/ring/fence infrastructure: `amdgpu_ib_get`, `amdgpu_ib_schedule`, `dma_fence_wait`.
  - Shared helper from `gfx_v9_0.h` for one power-brake path.
- Integration role:
  - Programs per-die register defaults at bring-up.
  - Adjusts SQ/XNACK behavior for newer MEC firmware.
  - Uses compute-ring-dispatched shaders to scrub SGPR/VGPR/LDS state as an EDC workaround.
  - Supplies a richer RAS backend than `gfx_v9_4.c`, including UTC block abstraction and watchdog-timeout inspection.
- Risks:
  - Strongly ASIC-specific assumptions are hard-coded: `CU_ID_MAX`, `SIMD_ID_MAX`, `WAVE_ID_MAX`, fixed thread dimensions, and per-ring dispatch choreography.
  - Scrub flows depend on both compute rings being ready and on writeback-pattern synchronization.
  - `gfx_v9_4_2_log_cu_timeout_status()` uses `if (!((i << 1) & status))`, which looks like a suspicious bit-test for per-wave status.
  - Many manual ISA arrays, register tables, and log strings are maintenance-heavy and error-prone.
  - Log text sometimes says `SED` while counters feed `ce_count`, so terminology is not fully consistent.
- Study notes:
  - `gfx_v9_4_2_utc_block` is the key abstraction: it normalizes indexed UTC/ATC ECC memories into one loop shape.
  - Compared with `gfx_v9_4.c`, this file moves more extraction logic to reusable helpers and macros like `SOC15_RAS_REG_FIELD_VAL`.
