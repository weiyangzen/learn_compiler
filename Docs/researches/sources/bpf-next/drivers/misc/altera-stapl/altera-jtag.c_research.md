# Research: sources/bpf-next/drivers/misc/altera-stapl/altera-jtag.c

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/altera-stapl/altera-jtag.c`
Purpose: JTAG engine implementing TAP state transitions, IR/DR scans, padding management, waits, and capture support for the STAPL interpreter.
Important symbols: `altera_transitions[]` and `altera_jtag_path_map[]` encode the TAP FSM; `altera_jinit()` initializes per-session state; `altera_irscan()`/`altera_drscan()` and swap variants are the main scan primitives.
Dependencies: firmware/slab/delay APIs, `misc/altera.h` for `struct altera_config`, and `jtag_io()` callback supplied by the config.
Integration role: execution backend for bytecode opcodes like `ISS`, `DS`, `WAIT`, and stop-state control in `altera.c`.
Risks: many buffers are resized manually and then bit-populated without explicit zeroing after allocation, so correctness depends on every bit being overwritten; low-level scan helpers return boolean-ish status while callers separately maintain TAP state assumptions.
Study notes: all data movement is bit-addressed, with optional pre/postamble concatenation; the engine normalizes unknown starting state by forcing reset-to-idle.
