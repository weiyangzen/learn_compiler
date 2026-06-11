# Research: sources/binutils-gdb/sim/bfin/proc_list.def

Source group: `group-000597-142fb4819ee4`
Grouped report: `Docs/researches/groups/group-000597-142fb4819ee4_research.md`

## `sources/binutils-gdb/sim/bfin/proc_list.def`
- Purpose: X-macro list of supported processor model numbers.
- Important symbols: `P(537)` is first and therefore the default model; `P(000)` represents the core-only fallback; `P(535)` is intentionally commented out.
- Integration role: reused by `machs.c` to generate both the per-model data table and the public model list, keeping ordering synchronized.
- Risks: ordering matters because arrays indexed by `MODEL_BF...` depend on this exact sequence.
- Study notes: the file is declarative only; all behavior is supplied by surrounding `#define P(...)` contexts.
