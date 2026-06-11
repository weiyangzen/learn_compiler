# Research: sources/binutils-gdb/sim/bpf/bpf-sim.c

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/bpf/bpf-sim.c`
- Purpose: hand-written eBPF simulator core for GDB/binutils `sim`, modeling 11 64-bit GPRs plus `bpf_pc`, decoding opcodes via `opcode/bpf.h`, and executing a large switch over `enum bpf_insn_id`.
- Important symbols/config: global architectural state `bpf_pc`, `bpf_regs[11]`; memory helpers `bpf_read_u{8,16,32,64}` / `bpf_write_u*`; CLI options `--bpf-set-program`, `--bpf-list-programs`, `--bpf-verify-program`, `--skb-data-offset`; decode struct `struct bpf_insn`; entry points `sim_open`, `sim_create_inferior`, `sim_engine_run`.
- Dependencies/integration: leans on generic sim core for memory (`sim_core_read_unaligned_*`), lifecycle/options (`sim_*` APIs), tracing (`trace_printf`), halt/signals (`sim_engine_halt`), and BFD/opcode helpers (`bpf_match_insn`, `bpf_extract_*`). It plugs PC/register accessors into `SIM_CPU`.
- Risks: architectural state is file-global rather than per-CPU; many TODO/XXX gaps remain (verifier, program-section start selection, pseudo-call stack handling, helper coverage, program listing); some format handling in `bpf_trace_printk` uses `assert(0)` on unsupported specifiers; endian branches in `bpf_read_u16/u32/u64` currently return the same conversion in both arms; `sim_open` references `STATE_CPU (sd, i)` before `i` is defined.
- Study notes: this is a minimal interpreter, not CGEN-generated. Compare its direct loop in `sim_engine_run` with generic CGEN runners in `sim/common` to see what framework pieces a non-CGEN target can bypass.
