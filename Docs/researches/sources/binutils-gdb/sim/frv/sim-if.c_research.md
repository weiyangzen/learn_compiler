# Research: sources/binutils-gdb/sim/frv/sim-if.c

Source group: `group-000616-24de944a634b`
Grouped report: `Docs/researches/groups/group-000616-24de944a634b_research.md`

## `sources/binutils-gdb/sim/frv/sim-if.c`
- Purpose: FR-V simulator front door. `sim_open` builds a `SIM_DESC`, chooses defaults, allocates per-CPU FR-V state, parses options, analyzes the program image, configures CGEN decode/disassembly state, and runs CPU-specific init via `frv_initialize`.
- Important symbols/config: defaults are `STATE_MODEL_NAME(sd) = "fr500"`, `current_alignment = STRICT_ALIGNMENT`, big-endian target order, and fallback memory creation using `FRV_DEFAULT_MEM_SIZE` if the user did not map memory. `free_state` is the local cleanup wrapper that also frees CPU allocations.
- Dependencies: generic sim framework (`sim_state_alloc`, `sim_parse_args`, `sim_config`, `sim_post_argv_init`), BFD/ELF (`bfd_get_arch`, `get_elf_backend_data`, `elf_elfheader(...)->e_flags`), FR-V CGEN glue (`frv_cgen_cpu_open_1`, `frv_cgen_init_dis`, `sim_cgen_disassemble_insn`), and FR-V cache init/term helpers.
- Integration role: bridges generic simulator lifecycle with FR-V-specific CPU descriptors, ELF flags, cache lifetime, and GDB/standalone inferior creation. `sim_create_inferior` also keeps `STATE_PROG_ARGV/ENVP` synchronized with GDB `run`.
- Risks: machine validation is strict and fails non-FRV objects early; ELF flags are copied once into all CPUs and may matter for ISA behavior elsewhere; default memory-at-4 probe assumes address `0` may intentionally stay unmapped; `frv_sim_close` only terminates caches, so full teardown depends on outer sim cleanup calling the right hooks.
- Study notes: follow `frv_options`, `frv_initialize`, and CGEN-generated FR-V decode/semantics to see how `CPU_ELF_FLAGS` and `STATE_ARCHITECTURE(sd)` influence execution.
