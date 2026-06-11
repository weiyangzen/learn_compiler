# Research: sources/bpf-next/tools/arch/s390/include/uapi/asm/sie.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/s390/include/uapi/asm/sie.h`
- Purpose: string/code tables and intercept-decode helpers for s390 SIE/diagnose/SIGP/program-interrupt analysis.
- Important symbols and deps: macro-expanded tables like `diagnose_codes`, `sigp_order_codes`, `icpt_prog_codes`, `icpt_insn_codes`, `sie_intercept_code`, plus `icpt_insn_decoder(insn)`.
- Integration/risk/study notes: this is more diagnostic metadata than executable logic. The decoder is intentionally macro-only/simple so userspace parsers can consume it without understanding C control flow.
