# Research: sources/bpf-next/arch/powerpc/perf/callchain.h

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/perf/callchain.h`
Purpose: shared declarations and small helpers for user callchain walking.

Important symbols/configuration: prototypes for `perf_callchain_user_64()` and `_32()`; `invalid_user_sp()` enforces width-specific alignment/top-of-stack constraints; `__read_user_stack()` performs safe aligned nofault user reads and explicitly avoids page-table walking fallback.

Dependencies/integration: used by both width-specific user callchain files and the common dispatcher.

Risks: `invalid_user_sp()` uses simple top/alignment filtering, so nonstandard but valid-looking user stacks still depend on later reads/signal-frame checks; nofault reads mean partial/unmapped frames terminate the walk immediately.

Study notes: this header encodes the basic safety policy for user stack access on interrupt context.
