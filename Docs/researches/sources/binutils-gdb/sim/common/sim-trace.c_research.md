# Research: sources/binutils-gdb/sim/common/sim-trace.c

Source group: `group-000602-397a5e69c891`
Grouped report: `Docs/researches/groups/group-000602-397a5e69c891_research.md`

## `sources/binutils-gdb/sim/common/sim-trace.c`
- Purpose: implements simulator trace option parsing, per-state/per-CPU trace state lifecycle, trace line formatting, buffered input/result capture, symbol lookup, and disassembly-backed tracing.
- Important symbols: `trace_options` defines CLI surface (`--trace-*`, `-t`, `--trace-file`, optional `--trace-range`); `set_trace_option_mask` updates `STATE_TRACE_FLAGS` and every `CPU_TRACE_FLAGS`, then recomputes `trace_any_p`; `sim_install_trace`, `trace_init`, and `trace_uninstall` register/init/free the module.
- Trace data path: `trace_prefix` primes one instruction’s textual prefix and flushes an unfinished prior trace as `trace_fmt_instruction_incomplete`; `save_data` archives typed operands/results into `TRACE_INPUT_*`; `trace_results` prints buffered inputs/results with a `::` divider at `last_input`.
- Dependencies: uses simulator state macros from `sim-main.h`, I/O/error helpers from `sim-io.h`, options/module hooks from `sim-options.h`, BFD + `dis-asm.h` for symbol loading and disassembly, and `sim-fpu.h` for FP rendering.
- Integration role: this is the core implementation behind `sim-trace.h` macros; target simulators call `trace_prefix`, `trace_input_*`, and `trace_result_*`, while the framework handles formatting and routing to stderr or a trace file.
- Risks: several `sprintf`/`vsprintf` calls write into fixed buffers (`TRACE_PREFIX`, local `buf[256]`) and rely on post-write overflow checks; `save_data` only checks `TRACE_INPUT_FMT` capacity before `memcpy`, so large or miscounted payloads could overrun `trace_input_data`; `trace_input_fpu*`/`trace_result_fpu1` store `sim_fpu` as `double` despite `trace_fmt_fpu` comment saying this is a workaround.
- Study notes: `--trace-semantics` is composite and toggles ALU/FPU/VPU/MEMORY/BRANCH; `--trace-linenum` implicitly enables instruction tracing; `trace_disasm` lazily caches the target disassembler per BFD; `trace_sym_value` is a linear search over cached symbols.
