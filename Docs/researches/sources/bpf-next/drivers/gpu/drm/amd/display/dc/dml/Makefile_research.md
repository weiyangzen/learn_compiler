# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/Makefile

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/Makefile`
- Purpose/integration: build rules for the Display Mode Library subtree; applies FPU/no-FPU flags, tunes frame-size warnings, and conditionally assembles DML objects into `AMD_DISPLAY_FILES`.
- Key symbols/deps: `dml_ccflags`, `dml_rcflags`, dynamic `frame_warn_flag`, large `CFLAGS_*/CFLAGS_REMOVE_*` tables, and `ifdef CONFIG_DRM_AMD_DC_FP` gating of the actual object list including per-generation DML/FPU sources.
- Risks/study notes: this file is important for ABI/tooling because many DML objects require FPU codegen while also stripping no-FPU flags; frame warning thresholds depend on KASAN/KCSAN/Clang settings, so build behavior is config-sensitive.
