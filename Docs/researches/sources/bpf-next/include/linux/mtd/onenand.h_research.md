# Research: sources/bpf-next/include/linux/mtd/onenand.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/onenand.h`
- Purpose: primary private interface for OneNAND devices.
- Key symbols: scan/release APIs, `struct onenand_chip` with hardware hooks, state, buffers, options, IRQ/completion/locking, helper macros for BufferRAM, Flex-OneNAND, options, and manufacturer IDs; platform data struct at end.
- Dependencies/integration: combines `flashchip` state machine with OneNAND register-level operations from `onenand_regs.h` and BBM support. Risk/study notes: many operations are replaceable board hooks, meaning behavior is highly platform-specific; comments document semantic ownership of fields and are worth following closely.
