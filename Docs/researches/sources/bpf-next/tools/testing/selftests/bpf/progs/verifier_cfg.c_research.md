# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_cfg.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_cfg.c`
- Purpose: exercises verifier CFG validation: unreachable instructions, out-of-range jumps, back-edges, and infinite loops.
- Important symbols/config: `unreachable*`, `out_of_range_jump*`, `loop*_back_edge`, `conditional_loop*`, `uncond_loop_after_cond_jmp`, and `never_ending_subprog()` / `uncond_loop_in_subprog_after_cond_jmp`.
- Dependencies/integration: plain `SEC("socket")` naked asm with expected `__msg`/`__msg_unpriv` diagnostics.
- Risks/study notes: distinguishes early `check_cfg()` style failures (“unreachable”, “jump out of range”, “back-edge”) from later infinite-loop detection after subprog expansion. Good compact map of verifier control-flow failure modes.
