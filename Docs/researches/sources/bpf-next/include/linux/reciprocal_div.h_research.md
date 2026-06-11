# Research: sources/bpf-next/include/linux/reciprocal_div.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/reciprocal_div.h`
Purpose: helper types and APIs for replacing division by mostly invariant 32-bit divisors with reciprocal-multiply sequences. This is performance infrastructure, especially relevant to code generation/JIT paths.

Important symbols/config: `struct reciprocal_value` plus `reciprocal_divide()` implement the basic algorithm; `struct reciprocal_value_adv` / `reciprocal_value_adv()` expose a more complex encoding for reduced operation count. The comments explicitly target JIT divide codegen and note a special-case exclusion for divisors `>= 1U << 31`.

Dependencies/integration: requires 64-bit multiplication (`u64`) and out-of-line reciprocal precomputation. ABI/tooling relevance is high for BPF JIT or other binary emitters that want predictable divide lowering.

Risks/study notes: advanced mode has sharp preconditions (`prec`, wide multiplier handling, pre-shift logic). Treat the pseudo-code comment as part of the API contract.
