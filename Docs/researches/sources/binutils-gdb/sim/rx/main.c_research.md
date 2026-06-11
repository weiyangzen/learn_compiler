# Research: sources/binutils-gdb/sim/rx/main.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rx/main.c`
- Purpose: standalone RX simulator CLI with execution-error policy controls.
- Important symbols/config: options `-t`, `-v`, `-d`, `-E`, `-e`, `-w`, `-i`, plus long `--exit/warn/ignore-*` options generated via `ACT(...)`; `done()` prints memory/stack/pipeline stats when verbose.
- Dependencies/integration: uses `execution_error_*`, `rx_load`, `sim_disasm_init`, and decoder longjmp flow through `decode_jmp_buf`.
- Risks/study notes: `-E` intentionally stops sim-arg parsing so remaining args belong to the simulated program; actual argv propagation into guest code is not visible here; defaults to exiting on execution errors unless overridden.
