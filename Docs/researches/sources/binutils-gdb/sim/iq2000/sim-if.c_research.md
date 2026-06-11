# Research: sources/binutils-gdb/sim/iq2000/sim-if.c

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/iq2000/sim-if.c`
Purpose: IQ2000 simulator entry points for opening a simulator instance and creating an inferior.

Important symbols/configuration: `sim_open` sets `STATE_MACHS`, default model `"iq2000"`, `current_alignment = STRICT_ALIGNMENT`, and `current_target_byte_order = BFD_ENDIAN_BIG`; it allocates CPU-private storage sized as `struct iq2000_sim_cpu`; it creates two memory regions using `IQ2000_INSN_*` and `IQ2000_DATA_*` constants. `sim_create_inferior` sets the PC from the BFD start address or `CPU2INSN(0)`.

Dependencies: simulator core (`sim_state_alloc`, `sim_parse_args`, `sim_config`, `sim_post_argv_init`), BFD, libiberty argv helpers, CGEN CPU descriptor setup (`iq2000_cgen_cpu_open_1`, `iq2000_cgen_init_dis`), and `sim-main.h`.

Integration role: architecture-specific bootstrap glue between generic sim infrastructure and the IQ2000 backend.

Risks: hard-coded big-endian/strict-alignment defaults may be easy to overlook during porting; startup always works through CPU 0 in `sim_create_inferior`; memory map is fixed to two regions and depends on the ELF constants matching the ISA model.

Study notes: `free_state` carefully tears down modules, CPU allocations, and sim state on every error path. The disassembler wrapper exists only to bind `sim_cgen_disassemble_insn` into the CPU descriptor.
