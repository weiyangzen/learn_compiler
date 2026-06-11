# Research: sources/bpf-next/arch/sparc/kernel/wuf.S

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/wuf.S`
- Purpose: SPARC32 window underflow trap handler, loading missing register windows from stack or escalating when the user stack is invalid.
- Important symbols/config: `fill_window_entry`, patched `fnwin_patch*` sites, `fwin_from_{kernel,user}`, `srmmu_fwin_stackchk`, and `window_underflow_fault` fallback.
- Dependencies/integration: uses the same trap-entry/WIM conventions as overflow handling, plus MMU no-fault probing to validate user stack readability.
- Risks/study notes: the handler temporarily occupies several windows while reconstructing the correct one, so understanding the O/W/T/I window comments is essential. Like `wof.S`, this is fragile control-flow glue, not generic assembly.
