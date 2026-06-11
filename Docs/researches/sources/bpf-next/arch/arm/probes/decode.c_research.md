# Research: sources/bpf-next/arch/arm/probes/decode.c

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/decode.c`
- Purpose: core ARM/Thumb probe decoder and small runtime capability probe layer. It initializes architecture-dependent PC/writeback behavior, provides condition-code predicates, rewrites instructions for emulation, and walks decode tables to classify a probed instruction.
- Important symbols: `find_str_pc_offset()`, `test_load_write_pc_interworking()`, `test_alu_write_pc_interworking()`, `probes_condition_checks[16]`, `prepare_emulated_insn()`, `set_emulated_insn()`, `decode_regs()`, `run_checkers()`, `probes_decode_insn()`.
- Dependencies: uses `cpu_architecture()`, `pt_regs`, `decode.h` table definitions, and per-ISA action/checker arrays supplied by kprobes code. `prepare_emulated_insn()` depends on `CONFIG_THUMB2_KERNEL` and Thumb width helpers.
- Integration role: shared decoding engine for ARM kprobes. Architecture-specific decode tables/actions feed into `probes_decode_insn()`, which returns whether a slot is needed, installs handlers, and records checker-produced metadata like `stack_space` and `register_usage_flags`.
- Risks: correctness depends on exact ARM/Thumb encoding semantics; `decode_regs()` mutates register fields for emulation and will silently reject unsupported register combinations; OR-table matching is stateful via `matched`, so malformed tables would misdecode broadly.
- Study notes: the emulation path first makes ARM instructions unconditional, because condition checking is handled before the handler runs; checker callbacks see `origin_insn`, not the rewritten one.
