# Research: sources/binutils-gdb/sim/rl78/cpu.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rl78/cpu.c`
- Purpose: RL78 CPU/register-bank model, reset initialization, condition evaluation, and trace-diff support.
- Important symbols/config: global mode flags (`verbose`, `trace`, `rl78_in_gdb`, `timer_enabled`, `rl78_g10_mode`, `g13_multiply`, `g14_multiply`); `RegBank`; `regbase_table` indexed by PSW bank bits; `init_cpu`; `get_reg`/`set_reg`; `condition_true`; trace helpers.
- Dependencies/integration: tightly coupled to `memory[]` from `mem.c` and RL78 SFR/register enums from `opcode/rl78.h`; stepping code in `rl78.c` uses these accessors extensively.
- Risks/study notes: register banks are memory-backed, so PSW bank changes alter register views implicitly; SP writes enforce even alignment and also mutate initialization tracking for stack regions; many globals make the simulator effectively singleton/stateful.
