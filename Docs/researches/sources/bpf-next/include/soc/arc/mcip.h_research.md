# Research: sources/bpf-next/include/soc/arc/mcip.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/arc/mcip.h`
Defines ARC MCIP/ARConnect register numbers, command encodings, BCR layouts, and small helpers to issue commands via auxiliary registers. Key pieces are `struct mcip_cmd`, `struct mcip_bcr`, `struct mcip_idu_bcr`, `mcip_idu_bcr_to_nr_irqs()`, and the inline helpers `__mcip_cmd*()`.

It depends on `arc_aux.h` for the actual register I/O. Integration role is the command path for inter-core interrupts, semaphores, debug controls, GFRC, and IDU programming. Risks are bitfield layout dependence on endianness and the requirement that callers serialize `__mcip_cmd_data()` sequences. Study note: command programming is split between `MCIP_WDATA` and `MCIP_CMD`, which is the key operational pattern.
