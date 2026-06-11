# Research: sources/binutils-gdb/sim/m4/sim_ac_option_hardware.m4

Source group: `group-000626-38bda9a2505c`
Grouped report: `Docs/researches/groups/group-000626-38bda9a2505c_research.md`

## `sources/binutils-gdb/sim/m4/sim_ac_option_hardware.m4`
Autoconf macro controlling hardware/device simulation support. `--enable-sim-hardware` toggles `WITH_HW`, conditionally includes `dv-sockser` support, defines `SIM_ENABLE_HW`, and exports `SIM_HW_CFLAGS` plus `SIM_HW_SOCKSER`. Integration role is enabling the device layer used by calls like `sim_hw_parse` in `sim-if.c`. Risk is low but operationally important: disabling hardware changes whether built-in peripherals exist, which can break board-level images while still allowing pure CPU simulation. Study it when simulator behavior differs between bare CPU and device-backed runs.
