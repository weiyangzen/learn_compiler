# Research: sources/binutils-gdb/sim/common/sim-module.c

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-module.c`
- Purpose: generic module lifecycle manager for install/init/resume/suspend/uninstall/info callbacks.
- Important symbols: `early_modules`, `sim_modules_detected`, `sim_pre_argv_init`, `sim_post_argv_init`, `sim_module_install_list`, `sim_module_init`, `sim_module_resume`, `sim_module_suspend`, `sim_module_uninstall`, `sim_module_add_*`.
- Dependencies: `sim-main.h` state storage, `sim-options`, `sim-io`, libiberty allocation helpers, generated `sim_modules_detected`.
- Integration role: backbone of simulator composition; standard modules are installed first, target/detected modules later, and lifecycle ordering is controlled here.
- Risks: install failure tears down all modules; callback order is deliberate and asymmetric (init/info in install order, suspend/uninstall in reverse order), so incorrect registration assumptions can cause subtle bugs.
- Study notes: this is the best file for understanding simulator startup sequencing around `sim_open`.
