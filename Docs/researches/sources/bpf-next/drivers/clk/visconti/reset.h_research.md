# Research: sources/bpf-next/drivers/clk/visconti/reset.h

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/visconti/reset.h`
Reset-controller type definitions for Visconti. `struct visconti_reset_data` is the static ABI (assert/deassert offsets and bit index), `struct visconti_reset` is the runtime container, and the file exports the generic ops and registration helper. Study note: this is shared by both reset-only users and clock gate descriptions that carry reset IDs.
