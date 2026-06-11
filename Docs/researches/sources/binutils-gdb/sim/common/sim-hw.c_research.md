# Research: sources/binutils-gdb/sim/common/sim-hw.c

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-hw.c`
- Purpose: hardware-device-tree subsystem installation, CLI handling, I/O bridging, and error/trace utilities.
- Important symbols: private `struct sim_hw`, `sim_install_hw`, `sim_hw_parse`, `sim_hw_print`, `merge_device_file`, `sim_cpu_hw_io_*`, `sim_hw_io_*`, `hw_vabort`, `hw_halt`, `do_hw_poll_read`.
- Dependencies: simulator module/options framework, hardware tree/device APIs (`hw-tree.h`, `hw-device.h`, `hw-main.h`, `hw-base.h`), callback errno state, stdio parsing helpers.
- Integration role: owns `STATE_HW(sd)`, builds the hardware tree, exposes `--hw-*` options, tracks current CPU/CIA for device-originated aborts, and routes device reads/writes between CPUs/system code and `hw_io_*`.
- Risks: CPU/CIA context is stored in mutable shared state, so correctness depends on execution model; `merge_device_file` trusts textual device descriptions; `--hw-trace` side-effects `/global-trace? true` through parsing.
- Study notes: this file is the operational glue for hardware-backed simulators; reading it after `sim-hw.h` and alongside hardware-tree implementations clarifies how devices become addressable memory mappings.
