# Research: sources/bpf-next/arch/loongarch/include/asm/perf_event.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/perf_event.h`
- Purpose/keys: perf/BPF register bridge macros `perf_arch_bpf_user_pt_regs()` and `perf_arch_fetch_caller_regs()`, storing IP in `csr_era` and frame address in `regs[3]`.
- Deps/role: used by perf and BPF stack sampling logic.
- Risks/notes: caller-reg capture is intentionally minimal and assumes standard frame usage.
