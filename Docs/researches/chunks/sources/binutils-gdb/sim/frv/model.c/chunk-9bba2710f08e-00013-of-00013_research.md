## `sources/binutils-gdb/sim/frv/model.c`

This chunk is the back half of the FR-V simulator model-definition file. It finishes `fr400_timing[]`, defines complete `fr450_timing[]` and `simple_timing[]` tables, then registers per-machine model metadata and CPU initialization hooks. The visible code is mostly declarative: it maps each `FRVBF_INSN_*` opcode to a model-specific timing function such as `model_fr450_add` and to one or more execution-unit tags like `UNIT_FR450_U_INTEGER`, `UNIT_FR450_U_BRANCH`, or `UNIT_SIMPLE_U_EXEC`.

Important symbols and configuration:
- `INSN_TIMING` arrays (`fr400_timing`, `fr450_timing`, `simple_timing`) are the core scheduling/profile tables.
- `WITH_PROFILE_MODEL_P` controls whether timing tables are compiled in; `TIMING_DATA(td)` becomes either `td` or `0`.
- `WITH_FAST` selects `frvbf_engine_run_fast` vs `frvbf_engine_run_full`.
- `WITH_SCACHE` affects `frvbf_imp_properties.scache` sizing.
- `frv_model_init`, `fr550_model_init`, `fr500_model_init`, `tomcat_model_init`, `fr400_model_init`, `fr450_model_init`, `simple_model_init` allocate per-CPU model-private state with `zalloc(sizeof(MODEL_*_DATA))`.
- `frvbf_prepare_run` lazily initializes `CPU_IDESC(cpu)` via `frvbf_init_idesc_table`.
- `frvbf_get_idata` exposes `CPU_IDESC(cpu)[inum].idata` to the generic simulator.
- `frv_init_cpu` and its per-machine clones wire register accessors, PC accessors, instruction-name lookup, opcode count, and engine entrypoints into `SIM_CPU`.
- `frv_models[]`, `fr450_models[]`, etc. and `const SIM_MACH ..._mach` bind user-visible machine names to model tables and init functions.

Dependencies visible in the chunk:
- Simulator framework types/macros: `SIM_CPU`, `SIM_MODEL`, `SIM_MACH`, `SIM_MACH_IMP_PROPERTIES`, `CPU_*`, `CPU_MODEL_DATA`.
- CGEN-generated instruction metadata: `CGEN_INSN`, `FRVBF_INSN__MAX`, `cgen_insn_name`, `FRVBF_INSN_*`.
- FR-V backend helpers/engines: `frvbf_fetch_register`, `frvbf_store_register`, `frvbf_h_pc_get`, `frvbf_h_pc_set`, `frvbf_engine_run_full`, `frvbf_engine_run_fast`, `frvbf_init_idesc_table`.
- Model-private structs and unit enums: `MODEL_FR450_DATA`, `UNIT_FR450_U_*`, `UNIT_SIMPLE_U_*`, etc.

Integration role:
- These tables are the bridge between decoded instructions and model-aware simulation/profiling.
- `SIM_MACH` instances such as `fr450_mach` and `simple_mach` expose architecture variants to the simulator core, each with width info (`32, 32`), available models, implementation properties, and startup hooks.
- The `simple` model intentionally collapses nearly every instruction onto `UNIT_SIMPLE_U_EXEC`, making it a functional or coarse-grained fallback rather than a detailed pipeline model.

Risks and review points:
- The timing tables are enormous, repetitive data blocks; manual maintenance risk is high, especially silent copy/paste misclassification of execution units or handler names.
- There are visible outliers worth checking against the generator/spec: `FRVBF_INSN_FTIRA` in `fr450_timing[]` uses `UNIT_FR450_U_EXEC` while neighboring trap-family entries use `UNIT_FR450_U_TRAP`; `FRVBF_INSN_CLDDF` is assigned `UNIT_FR450_U_GR_LOAD` while nearby floating loads mostly use `UNIT_FR450_U_FR_LOAD`.
- Per-machine `*_init_cpu` functions are near-identical boilerplate, so divergence bugs can appear if one variant is edited and others are missed.
- If `WITH_PROFILE_MODEL_P` is off, machine descriptors still exist but timing pointers become `0`; any downstream code must tolerate absent timing data.

Study notes:
- Read this chunk as two layers: first, opcode-to-unit timing declarations; second, machine registration and CPU wiring.
- The timing-array order appears to follow the global opcode enum, which makes diffing generated output easier but also makes human auditing difficult.
- `simple_timing[]` is useful as a baseline when comparing more detailed model tables because it shows the same opcode surface with almost no pipeline specialization.
