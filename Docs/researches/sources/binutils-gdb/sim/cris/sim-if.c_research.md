# Research: sources/binutils-gdb/sim/cris/sim-if.c

Source group: `group-000609-88c53c13d903`
Grouped report: `Docs/researches/groups/group-000609-88c53c13d903_research.md`

## `sources/binutils-gdb/sim/cris/sim-if.c`
Purpose: CRIS simulator front door. It parses CRIS-specific CLI options, analyzes/loads the program image, builds a Linux-like initial memory/stack/env/auxv layout, optionally loads an ELF interpreter, allocates simulator memory regions, initializes CPU state, and provides `sim_open`, `sim_create_inferior`, and disassembly glue.

Important symbols/configuration: `cris_options` defines `--cris-cycles`, `--cris-trace`, `--cris-naked`, `--cris-program-offset`, `--cris-start-address`, `--cris-900000xx`, and `--cris-unknown-syscall`. Global state is mostly file-static: `cris_bare_iron`, `cris_have_900000xxif`, `cris_start_address`, `cris_program_offset`, `cris_unknown_syscall_action`, plus ELF-loader scratch globals `exec_load_addr`, `interp_load_addr`, `interp_start_addr`. Core helpers are `cris_option_handler`, `cris_load_elf_file`, `cris_offset_sections`, `cris_get_progbounds`, `cris_handle_interpreter`, and `cris_disassemble_insn`.

Dependencies: Heavy use of BFD/ELF internals (`elf_tdata`, program headers, section mutation), GNU sim state/macros (`STATE_*`, `sim_*`), CGEN CPU descriptors, and host process state (`environ`). Optional hardware integration is gated by `WITH_HW`.

Integration role: This file bridges generic simulator infrastructure and the CRIS target model. It passes trace/profile flags into per-CPU `cris_sim_cpu`, installs the CRIS disassembler, allocates core regions, sets SP/start PC, and calls `cris_set_callbacks` from `traps.c` so syscalls and pipes use CRIS-specific behavior.

Risks: Many settings are global statics rather than per-`SIM_DESC`, so concurrent instances or reuse across runs are fragile. ELF loading relies on program headers while section offsetting mutates sections/start address separately, so offset semantics are split. Linux emulation is intentionally partial and hardcoded: 8 KiB pages, fixed stack/env locations, fixed interpreter load at `0x40000`, synthetic auxv values, and simplified failure handling around memory writes.

Study notes: The most important control path is `sim_open`. For process startup semantics, study the env/stack block writer and auxv builders (`aux_ent_*`). For loader behavior, compare `cris_load_elf_file` with generic `sim-load.c` and note why CRIS wants PT_LOAD-driven loading.
