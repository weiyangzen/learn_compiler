# Research: sources/bpf-next/arch/s390/include/asm/ap.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/ap.h`
Purpose/role: inline hardware interface for s390 Adjunct Processor queues and the `PQAP`, `NQAP`, `DQAP` family of instructions. It defines queue identifiers/status structures plus wrappers like `ap_tapq()`, `ap_qci()`, `ap_aqic()`, `ap_nqap()`, and `ap_dqap()`.

Dependencies/integration: relies on `asm-extable.h` for instruction-availability fixups, register-pair conventions, and AP queue status layouts. Risks/study notes: many operations directly encode function bits into GR0, `ap_dqap()` has special partial/truncation signaling via `response_code = 0xFF` and optional residual GR0 state, and callers must treat the packed bitfield structs as architected ABI.
