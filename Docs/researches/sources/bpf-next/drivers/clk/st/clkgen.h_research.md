# Research: sources/bpf-next/drivers/clk/st/clkgen.h

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/st/clkgen.h`
- Purpose: shared low-level register-field helpers for ST clockgen drivers.
- Important symbols/configuration: `struct clkgen_field`, `CLKGEN_FIELD()`, `clkgen_read()`, `clkgen_write()`, `CLKGEN_READ`, and `CLKGEN_WRITE`.
- Dependencies/integration: all ST clockgen drivers consume these macros for typed field access; `extern spinlock_t clkgen_a9_lock` links to `clkgen-pll.c`.
- Risks/study notes: `clkgen_write()` does unlocked read-modify-write, so callers must provide locking when concurrent access matters.
