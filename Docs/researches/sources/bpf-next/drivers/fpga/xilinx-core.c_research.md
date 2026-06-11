# Research: sources/bpf-next/drivers/fpga/xilinx-core.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fpga/xilinx-core.c`
- Purpose: shared implementation for Xilinx Spartan-6/7-series style slave-serial managers, factoring GPIO protocol/state handling away from transport-specific drivers.
- Important symbols: GPIO helpers `get_done_gpio()`, `wait_for_init_b()`, and manager ops `xilinx_core_state`, `xilinx_core_write_init`, `xilinx_core_write`, `xilinx_core_write_complete`; `xilinx_core_devm_gpiod_get()` supports legacy GPIO property names for `"xlnx,fpga-slave-serial"`.
- Dependencies/integration: requires a transport-specific `struct xilinx_fpga_core` with `dev` and `write()` callback; integrates with gpiod and `devm_fpga_mgr_register()`.
- Risks: partial reconfiguration is explicitly rejected. Completion relies on repeated extra clocking by `core->write()` with `0xff`, so transport drivers must preserve that behavior accurately. Timeout/error reporting depends on optional `init_b`.
- Study notes: this file encodes the protocol contract for derived drivers: assert/deassert `prog_b`, wait on `init_b`, stream data through transport callback, then clock until `DONE`.
