# Research: sources/bpf-next/arch/parisc/kernel/perf_asm.S

Source group: `group-000804-404d12144bf7`
Grouped report: `Docs/researches/groups/group-000804-404d12144bf7_research.md`

## `sources/bpf-next/arch/parisc/kernel/perf_asm.S`
- Purpose: low-level assembly backend for the legacy perf driver, handling enable/disable of counters and bit-serial reads/writes of remote diagnose registers (RDRs) on PCX-U and PCX-W class CPUs.
- Important symbols/configuration: `perf_intrigue_enable_perf_counters`, `perf_intrigue_disable_perf_counters`, `perf_rdr_shift_in_W`, `perf_rdr_shift_out_W`, `perf_rdr_shift_in_U`, `perf_rdr_shift_out_U`. Macros encode raw `mtdiag/mfdiag/stdiag/sfdiag` instructions, and `DR2_SLOW_RET` is explicitly set for remote-diagnose timing rules.
- Dependencies: PA-RISC assembly/linkage macros and the C-side expectations in `perf.c` about calling conventions and returned 64-bit chunks.
- Integration role: this file is the only code that directly speaks the diagnostic-register protocol. `perf.c` builds logical RDR images; this file performs the hardware shifts and per-RDR access sequences.
- Risks: the large computed-branch dispatch tables are highly CPU-specific and difficult to audit; many RDRs have custom “read then immediately write back” sequences to avoid unsafe transient states; correctness depends on exact ERS timing/nop/sync patterns.
- Study notes: treat the `_U` and `_W` implementations separately. The main conceptual model is: load staging register, branch to RDR-specific micro-sequence, shift data in/out, then restore DR2.
