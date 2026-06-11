# Research: sources/binutils-gdb/sim/testsuite/bfin/se_ssstep_dagprotviol.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_ssstep_dagprotviol.S`
Purpose: priority test between supervisor single-step exceptions and DAG protection violations. It ensures both are observed, with the faulting memory access classified as DAG protection violation while single-step still counts across the instruction stream.

Important symbols/configuration: boot enables single-step by writing `SYSCFG=1`. `BEGIN` executes a few `I* += 2` increments, then `R7 = [P0]` where `P0` still points at an MMR, intentionally causing DAG protection violation, followed by `EXCPT 2` to disable single-step. `XHANDLE` distinguishes `EXCAUSE 0x02` (disable single-step), `0x10` (single step, increments `R5`), and `0x23` (DAG protection violation, increments `R4` and bumps `RETX` by 2). Final checks assert `R5 == 7` and `R4 == 1`.

Dependencies: `gen_int.inc`, `mmrs.inc`, and the full EVT bootstrap are required. The test relies on correct supervisor/user stack setup and on `P0` still referencing MMR space from initialization.

Integration role: good combined exception-priority regression for the simulator’s sequencer, especially where trace/single-step and memory-protection faults overlap. It also tests exception restart by skipping the offending load.

Risks: the expected single-step count is very specific to instruction sequencing; pipeline differences or undocumented hardware nuances could change it. Because the handler is multi-purpose, wrong `EXCAUSE` decoding would derail several checks at once.

Study notes: `R7 = [P0]` is the only intentional illegal memory access; everything else exists to position and count single-step exceptions around it.
