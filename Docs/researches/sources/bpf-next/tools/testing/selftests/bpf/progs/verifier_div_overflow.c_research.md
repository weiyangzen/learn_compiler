# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_div_overflow.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_div_overflow.c`
- Purpose: validates division/modulo overflow behavior for `INT_MIN/-1` and `LLONG_MIN/-1`, especially ensuring JITs use unsigned lowering where needed.
- Important symbols/config: `div32/64_overflow_check_*` and `mod32/64_overflow_check_*` expect non-crashing defined outputs.
- Dependencies/integration: uses `INT_MIN`/`LLONG_MIN`; no helpers.
- Risks/study notes: distinct from `verifier_div_mod_bounds.c`: here the focus is runtime/JIT safety, not verifier scalar bounds. The comment explicitly ties it to avoiding hardware exceptions.
