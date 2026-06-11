# Research: sources/bpf-next/tools/perf/util/perf_regs.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf_regs.c`
- Purpose: central architecture-dispatch layer for register masks, register names, IP/SP canonical registers, SDT operand parsing, and cached register value extraction.
- Important symbols: `perf_sdt_arg_parse_op`, `perf_intr_reg_mask`, `perf_user_reg_mask`, `perf_reg_name`, `perf_reg_value`, `perf_arch_reg_ip`, `perf_arch_reg_sp`.
- Dependencies/integration: routes on ELF `e_machine` to the arch backend files; `perf_reg_value` works against `struct regs_dump` cache state from sampled register payloads.
- Risks/study notes: unsupported architectures log and fall back to empty/zero/`"unknown"` results; `perf_reg_value` assumes `regs->mask` ordering matches the packed `regs` array.
