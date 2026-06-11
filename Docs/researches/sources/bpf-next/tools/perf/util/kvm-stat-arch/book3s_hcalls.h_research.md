# Research: sources/bpf-next/tools/perf/util/kvm-stat-arch/book3s_hcalls.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/kvm-stat-arch/book3s_hcalls.h`
PowerPC Book3S hypercall code-to-name table exposed as a macro list. It feeds `define_exit_reasons_table()` in the PowerPC KVM stat code. ABI relevance is semantic only: these numeric mappings determine report labels. Risk is stale mappings if kernel hypercall definitions evolve.
