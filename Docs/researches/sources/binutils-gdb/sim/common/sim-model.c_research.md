# Research: sources/binutils-gdb/sim/common/sim-model.c

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-model.c`
- Purpose: installable model-selection subsystem mapping architectures/machs/models to CPU initialization.
- Important symbols: `sim_model_install`, `sim_model_set`, `sim_model_lookup`, `sim_mach_lookup`, `sim_mach_lookup_bfd_name`, `model_option_handler`, `sim_model_init`.
- Dependencies: BFD architecture scanning, machine/model tables from target code, module/options framework.
- Integration role: resolves user-selected `--model` or `STATE_ARCHITECTURE` into per-CPU `CPU_MACH`/`CPU_MODEL` and runs both machine-level and model-level init hooks.
- Risks: init logic assumes homogeneous multiprocessors and only checks CPU 0 against `STATE_ARCHITECTURE`; model selection mutates all CPUs when `cpu == NULL`.
- Study notes: read alongside `sim-model.h`; this is the control plane, while the header defines the data model targets must populate.
