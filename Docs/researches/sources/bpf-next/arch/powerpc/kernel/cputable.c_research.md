# Research: sources/bpf-next/arch/powerpc/kernel/cputable.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cputable.c`
- Purpose: runtime CPU identification and active `cpu_spec` installation.
- Important symbols: `the_cpu_spec`, `cur_cpu_spec`, `powerpc_base_platform`, `set_cur_cpu_spec()`, `setup_cpu_spec()`, `identify_cpu()`, `identify_cpu_name()`, and optional jump-label initializers.
- Dependencies: included `cpu_specs.h` table, feature fixups via `cpu_setup` callbacks, KASAN-safe `memcpy`, and static-branch infrastructure under `CONFIG_JUMP_LABEL_FEATURE_CHECKS`.
- Integration role: matches PVR against `cpu_specs[]`, copies the chosen template into a single live `the_cpu_spec`, applies fixups like KUAP-on-PPC32, preserves old PMC info across logical-PVR overrides, and invokes early setup on ppc64/BookE.
- Risks/study notes: first-match semantics make table ordering critical; `setup_cpu_spec()` mutates copied specs in-place, so later code must read `cur_cpu_spec`, not static table entries.
