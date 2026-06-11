# Research: sources/bpf-next/drivers/misc/sgi-gru/gru_instructions.h

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/gru_instructions.h`
- Purpose: GRU instruction encoding definitions plus inline helpers to build, start, and inspect GRU control-block operations.
- Important symbols: `struct gru_instruction_bits`, `struct gru_instruction`, opcode/exopcode/xtype/IAA/IMA constants, inline issuers like `gru_vload`, `gru_bcopy`, `gru_gamerr`, `gru_start_instruction`, status helpers `gru_check_status`, `gru_wait`.
- Dependencies: architecture-specific cache flush/store ordering, external slow-path helpers `gru_check_status_proc`, `gru_wait_proc`, `gru_get_cb_exception_detail`.
- Integration role: low-level command ABI between CPU code and GRU hardware mapped memory.
- Risks: heavy reliance on packed bitfield layout and exact hardware semantics; portability is intentionally nonexistent. Command start ordering is subtle: ordered store of low word, `mb()`, then cache flush.
- Study notes: treat this header as hardware ISA documentation. The inline helpers write fields first, then arm execution via the low 64-bit command word.
