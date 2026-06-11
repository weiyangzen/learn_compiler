# Research: sources/bpf-next/include/video/hecubafb.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/hecubafb.h`
Purpose: board-abstraction header for the Hecuba framebuffer driver. Important symbols are Apollo controller opcodes, Hecuba bus control bits, `struct hecubafb_par` for common driver state, and `struct hecuba_board` for board-specific transport, GPIO, ACK wait, and init/remove hooks. Dependencies are framebuffer and module types supplied elsewhere; integration is a split between generic controller logic and board drivers; the main risks are callback contract ambiguity, ACK wait semantics living only in comments, and no explicit ownership/lifetime rules for the board hooks. Study note: implementations of `wait_for_ack`, `set_ctl`, and the `send_command`/`send_data` pair will define the real bus behavior.
