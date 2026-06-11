# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/Makefile

Source group: `group-001412-084ac4d54fe5`
Grouped report: `Docs/researches/groups/group-001412-084ac4d54fe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/Makefile`
This is the Kbuild fragment for the `dc/dml2_0` AMD display-mode-library subtree. Its main job is to set per-object compiler flags, publish include paths for the DML2/DML21 source layout, and append the resulting object lists into the broader `AMD_DISPLAY_FILES` aggregation.

Important configuration and symbols:
- `dml2_ccflags := $(CC_FLAGS_FPU)` and `dml2_rcflags := $(CC_FLAGS_NO_FPU)` define the default FPU policy.
- `frame_warn_limit` is derived from `CONFIG_FRAME_WARN`, `CONFIG_KASAN`, `CONFIG_KCSAN`, `CONFIG_CC_IS_CLANG`, and `CONFIG_COMPILE_TEST`; only if the configured warning threshold is lower than the computed limit does it emit `frame_warn_flag := -Wframe-larger-than=...`.
- `subdir-ccflags-y` adds a wide set of include roots under `dml2_0` and `dml21`, including `src/dml2_core`, `src/dml2_mcg`, `src/dml2_dpmm`, `src/dml2_pmo`, `src/inc`, and top-level `inc`.
- `DML2_ABS_PATH`, `DML2_C_FILES`, and `DML2_RELATIVE_O_FILES` use `find` plus `patsubst` to discover every `.c` file and synthesize per-object `CFLAGS_*` / `CFLAGS_REMOVE_*` assignments.
- Special overrides matter: `display_mode_core.o`, `dml2_core_dcn4_calcs.o`, and `dml2_core_utils.o` get FPU plus `frame_warn_flag`; `dml2_wrapper.o` and `dml21_wrapper.o` are explicitly forced to `NO_FPU`.
- `DML2` and `DML21` enumerate the actual linked object sets; both are prefixed with `$(AMDDALPATH)` and appended to `AMD_DISPLAY_FILES`.

Dependencies and integration role:
- Depends on kernel build machinery and externally defined variables such as `FULL_AMD_DISPLAY_PATH`, `AMDDALPATH`, `CC_FLAGS_FPU`, and `CC_FLAGS_NO_FPU`.
- Integrates the DML2/DML21 calculation code into the AMD display driver by contributing object files to the parent display build.

Risks and study notes:
- The blanket `find`-based flag assignment means newly added `.c` files silently inherit FPU unless manually overridden; that is important for wrapper or kernel-facing code that must avoid FPU usage.
- The build behavior depends on path correctness and on `find` seeing the intended file set; unexpected files in the subtree could receive flags automatically.
- The special-case `CFLAGS_REMOVE_*` rules are easy to miss during maintenance, so start code study from the explicit overrides and the `DML2`/`DML21` object lists.
