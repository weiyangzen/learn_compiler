# Research: sources/bpf-next/tools/arch/x86/tools/gen-cpu-feature-names-x86.awk

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/tools/gen-cpu-feature-names-x86.awk`
- Build-time generator that turns `cpufeatures.h` into a `cpu_feature_names[]` array indexed by feature/bug bit number.
- It matches `#define X86_FEATURE_*` and `#define X86_BUG_*` lines, extracts the parenthesized numeric expression, and emits sparse designated initializers. Risk is format fragility: it assumes macro definitions keep the current textual shape, especially the numeric expression syntax and naming pattern.
