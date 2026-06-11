# Research: sources/bpf-next/drivers/soundwire/intel_auxdevice.h

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/intel_auxdevice.h`
- Purpose: small public header for the Intel auxiliary-link driver.
- Important symbols/config:
  - Declares `intel_link_startup()`, `intel_link_process_wakeen_event()`, `intel_resume_child_device()`.
  - Defines `struct sdw_intel_link_dev` containing the `auxiliary_device` plus `sdw_intel_link_res`.
  - Provides `auxiliary_dev_to_sdw_intel_link_dev()`.
- Dependencies/integration:
  - Used by `intel_init.c` for link device allocation and by the auxdriver implementation.
- Risks:
  - Very little logic here; correctness depends on consistent embedding/lifetime assumptions.
- Study notes: this is the type glue between the controller-level init library and the per-link auxiliary driver.
