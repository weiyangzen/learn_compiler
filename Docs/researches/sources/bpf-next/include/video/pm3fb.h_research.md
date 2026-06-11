# Research: sources/bpf-next/include/video/pm3fb.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/pm3fb.h`
Purpose: very large register/bit definition header for 3DLabs Permedia3 framebuffer, RAMDAC, overlay, 2D, and core engine programming. Important symbols are the major MMIO register blocks (control, memory, video, overlay, RAMDAC, framebuffer/localbuffer/core, 2D aliases), the many field-construction macros, `PM3FBIO_RESETCHIP`, and hardware limits like FIFO size and max pixel clock. Integration is direct pm3fb hardware programming across display timing, cursor, overlay, and accelerated 2D paths; risks are alias-heavy register naming, state sequencing through `And`/`Or` shadow registers, and partial omission markers (`/* ... */`) in the visible snippet. Study note: separate display/RAMDAC setup from framebuffer/core-engine and from the dedicated 2D alias path.
