# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_subreg.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_subreg.c`
- Purpose: broad zero-extension/sign-extension test matrix for 32-bit ALU operations, endian conversions, narrow loads, and a few bound-propagation corner cases.
- Key symbols: dozens of `SEC("socket")` programs named by op (`add32_*`, `sub32_*`, `arsh32_*`, `ldx_*`, etc.); use `bpf_get_prandom_u32` plus high-bit pollution to prove upper 32 bits are cleared after subregister-defining instructions.
- Dependencies/integration: uses `bpf_misc.h` metadata like `__description`, `__retval`, `__success_unpriv`, and targeted verifier log assertions for signed-range cases.
- Risks/study notes: many tests encode “unreachable divide-by-zero” as proof obligations, so verifier/JIT optimizations that change path reasoning can affect them; useful as the main reference for BPF subregister semantics and 32-bit ALU correctness.
