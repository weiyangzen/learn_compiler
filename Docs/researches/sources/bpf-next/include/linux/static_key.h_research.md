# Research: sources/bpf-next/include/linux/static_key.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/static_key.h`
- Purpose / key symbols / deps: compatibility include forwarding to `<linux/jump_label.h>`.
- Integration / risks / study notes: no standalone semantics; it preserves older include usage while tying “static key” users to jump-label infrastructure.
