# Research: sources/binutils-gdb/sim/erc32/exec.c

Source group: `group-000610-cf08f43f184a`
Grouped report: `Docs/researches/groups/group-000610-cf08f43f184a_research.md`

## `sources/binutils-gdb/sim/erc32/exec.c`
- Purpose: core SPARC/ERC32 instruction decoder/executor, including integer ALU ops, control flow, load/store semantics, trap generation, interrupt acceptance, register-window effects, and FPU instruction execution/timing.
- Important symbols/config: large opcode constant table (`ADD`, `LD`, `JMPL`, `FADDs`, etc.), PSR/FSR bit macros, trap codes, timing constants (`T_LD`, `T_STD`, `TRAP_C`), plus helpers like `add_cc`, `sub_cc`, `mul64`, `div64`, `dispatch_instruction`, `fpexec`, `execute_trap`, `check_interrupts`, `chk_asi`.
- Dependencies/integration: depends on `memory_read`, `memory_write`, `memory_iread`, `set_fsr`, `get_accex`, `clear_accex`, `ebase.simtime`, `irqarr`, and global flags like `sparclite`, `ift`, `nfp`; it is the CPU-semantics half paired with `erc32.c`’s device/memory model.
- Risks: decode is table-and-switch heavy with many magic constants, so ISA corner cases are easy to regress; host endianness handling for double FP values is manual; `div64` assumes `long long` support; latency/interlock modeling is intentionally approximate rather than a full pipeline model.
- Study notes: instruction classes are split by top-level `op`; load-delay tracking uses `ildreg`/`ildtime`; FPU hazards use `ftime`/`ltime`/`fhold`; trap entry rewrites PSR/TBR and saves `%pc/%npc` into the next window.
