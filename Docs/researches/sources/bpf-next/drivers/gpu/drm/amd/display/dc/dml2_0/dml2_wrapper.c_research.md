# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_wrapper.c

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_wrapper.c`
- Purpose: top-level lifecycle and validation dispatcher for DML2 vs DML2.1.
- Important symbols: `dml2_allocate_memory`, `dml2_create`, `dml2_destroy`, `dml2_reinit`, `dml2_validate`, and internal `dml2_init`.
- Dependencies: depends on architecture/version checks, DML2.1 wrappers, FPU wrapper helpers, and `dc_fpu.h` for allocation/free within `DC_RUN_WITH_PREEMPTION_ENABLED`.
- Integration role: this is the public entry point used by DC state creation/validation to construct and invoke the right DML backend.
- Risks: project selection is entirely driven by `dce_version`; visible code does not show explicit initialization of every `dml2_context` field after allocation beyond `vzalloc` zeroing and config/project setup.
- Study notes: `dml2_validate` is only a dispatcher; almost all real policy and programming work lives in `dml2_wrapper_fpu.c`.
