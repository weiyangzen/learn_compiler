# Research: sources/bpf-next/include/dt-bindings/reset/sun9i-a80-de.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun9i-a80-de.h`
Reset IDs for the A80 display engine sub-block, separating front-end (`RST_FE*`), back-end (`RST_BE*`), DRC, DEU, and merge resets. It is a narrow DT ABI header likely paired with a DE reset controller, and the small contiguous numbering suggests direct register-bit mapping. Study note: distinguish these DE-local resets from the broader CCU resets in `sun9i-a80-ccu.h`.
