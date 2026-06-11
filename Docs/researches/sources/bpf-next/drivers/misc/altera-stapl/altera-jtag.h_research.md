# Research: sources/bpf-next/drivers/misc/altera-stapl/altera-jtag.h

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/altera-stapl/altera-jtag.h`
Purpose: public definitions for the STAPL JTAG state machine and execution context.
Important symbols: `enum altera_jtag_state`, `struct altera_jtag` for buffers and stop states, and `struct altera_state` combining config, JTAG state, message buffer, and VM stack.
Dependencies: relies on `struct altera_config` from `misc/altera.h`.
Integration role: shared ABI between interpreter and JTAG engine.
Risks: fixed stack/message sizes (`ALTERA_STACK_SIZE`, `ALTERA_MESSAGE_LENGTH`) constrain interpreter behavior and can surface as overflow errors.
Study notes: `dr_length`/`ir_length` track allocated bit capacity, not current scan length.
