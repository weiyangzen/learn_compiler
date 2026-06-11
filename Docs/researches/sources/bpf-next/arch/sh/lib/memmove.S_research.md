# Research: sources/bpf-next/arch/sh/lib/memmove.S

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/lib/memmove.S`
- Purpose: overlap-safe memory move.
- Important symbols: if `dst > src`, jumps to `memcpy` because that implementation copies in decreasing order; otherwise performs forward-copy logic with alignment jump table.
- Dependencies/integration: depends on the chosen `memcpy` semantics being backward-copying.
- Risks/study notes: the `memcpy` delegation is only safe because of that implementation detail; changing `memcpy` direction would silently break overlap handling.
