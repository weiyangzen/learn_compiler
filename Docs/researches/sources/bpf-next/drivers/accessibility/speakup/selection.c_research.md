# Research: sources/bpf-next/drivers/accessibility/speakup/selection.c

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/selection.c`
- Purpose: asynchronous cut/paste bridge between Speakup review commands and console selection APIs.
- Important symbols: globals `spk_xs/spk_ys/spk_xe/spk_ye`, `spk_sel_cons`; worker structs `speakup_sel_work` and `speakup_paste_work`; public entry points `speakup_set_selection`, `speakup_cancel_selection`, `speakup_paste_selection`, `speakup_cancel_paste`.
- Dependencies: kernel workqueues, console selection helpers (`clear_selection`, `set_selection_kernel`, `paste_selection`), TTY refcount helpers, global foreground console state.
- Integration role: decouples selection/paste actions from keyboard context by scheduling work on `WORK_CPU_UNBOUND`, avoiding direct console manipulation in the hot path.
- Risks: correctness relies on careful `tty` ownership via `cmpxchg`/`xchg`, memory barriers, and cancel ordering; only one selection and one paste work item can be pending.
- Study notes: selection is validated against the current foreground console before applying, and the stored coordinates are converted from zero-based Speakup positions to one-based `tiocl_selection` fields.
