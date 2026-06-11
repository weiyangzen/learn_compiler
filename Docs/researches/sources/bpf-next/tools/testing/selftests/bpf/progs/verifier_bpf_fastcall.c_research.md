# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bpf_fastcall.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bpf_fastcall.c`
- Purpose: selftests for verifier/JIT `bpf_fastcall` recognition and spill/fill elision around `bpf_get_smp_processor_id()`, plus related kfunc rewrite cases.
- Important symbols/config: many `SEC("raw_tp")` naked asm programs; `__arch_*`, `__xlated`, `__log_level`, and `__msg` annotations encode expected translated instruction streams and stack depth. `simple`, `canary_*`, `wrong_*`, `partial_pattern`, `min_stack_offset`, `bad_*`, `invalidate_one_subprog*`, `subprogs_use_independent_offsets`, `may_goto_interaction_*`, `bpf_loop_interaction*`, `cumulative_stack_depth*`, and kfunc tests each isolate a verifier rewrite edge case.
- Dependencies/integration: depends on libbpf test annotations from `bpf_misc.h`, helper IDs from `bpf_helpers.h`, raw instruction construction from `filter.h`, and kfunc declarations from `bpf_kfuncs.h`; it feeds the verifier selftest harness by asserting accept/reject and exact xlated forms.
- Risks/study notes: architecture-specific behavior matters heavily here: x86 verifier rewrites helper calls, while arm64/riscv64 leave them to JIT, so instruction indexes are part of the contract. Main study theme is when stack slots cease to be “private” enough for fastcall rewrite: aliasing through fixed/varying offsets, helper/subprog writes, different sizes/bases/regs, `may_goto`, `bpf_loop`, cumulative stack accounting, and kfunc call-site rewriting.
