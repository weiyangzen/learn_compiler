# Research: sources/binutils-gdb/sim/mips/interp.c

Source group: `group-000629-fb4d28630d47`
Grouped report: `Docs/researches/groups/group-000629-fb4d28630d47_research.md`

## `sources/binutils-gdb/sim/mips/interp.c`
Central MIPS simulator glue for the GDB `sim` framework. It owns simulator bring-up (`sim_open`), command-line options, board/memory-map setup, monitor/firmware emulation, register fetch/store hooks, reset, exception dispatch, coprocessor helpers, and trace-file support.

Important symbols/configuration:
- `sim_open`, `sim_create_inferior`, `mips_sim_close`, `ColdReset`
- `mips_option_handler` with `--dinero-trace`, `--dinero-file`, `--firmware`, `--board`, `--info-memory`
- Firmware trap machinery via `RSVD_INSTRUCTION*`, `idt_monitor_base`, `pmon_monitor_base`, `lsipmon_monitor_base`
- Exception and debug flow in `signal_exception`, `mips_core_signal`, `mips_cpu_exception_*`
- Register ABI bridge in `mips_reg_fetch` / `mips_reg_store`
- CP0/CP1/MDMX-facing helpers: `decode_coproc`, `cop_lw/ld/sw/sd`, `mips16_entry`

Dependencies/integration:
- Depends heavily on `sim-main.h` macros/state layout, BFD ELF headers, simulator core APIs (`sim_*`, `sim_hw_parse`, `sim_do_commandf`), generated instruction metadata (`itable`)
- Integrates generated execution engines with runtime state, board devices, firmware stubs, and GDB register access

Risks:
- Explicit comment notes current address translation truncates to 32 bits; several memory/firmware assumptions depend on that
- Register numbering/widths are tightly coupled to GDB conventions and compile-time target settings
- Reserved-instruction firmware traps are ISA-fragile by design
- Board setup is hardcoded and side-effectful; small config changes can alter memory aliases/device wiring substantially
- `sim_monitor` implements only a narrow syscall/monitor subset and some paths are intentionally incomplete or warning-only

Study notes:
- Read `sim_open` first for lifecycle and memory/device topology
- Then trace `signal_exception` and `sim_monitor` to understand stop/restart behavior and monitor emulation
- `mips_reg_fetch/store` are the key host/target endian and width conversion points
