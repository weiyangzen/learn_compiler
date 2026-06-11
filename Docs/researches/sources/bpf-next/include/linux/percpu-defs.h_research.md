# Research: sources/bpf-next/include/linux/percpu-defs.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/percpu-defs.h`
- Low-level declaration, section-placement, pointer, and operation macros for per-CPU data; this is the foundational layer below `linux/percpu.h`.
- Important symbols include the `DECLARE_/DEFINE_PER_CPU*` family, section-selection macros, weak-definition handling for module/alpha-like cases, pointer translation helpers (`per_cpu_ptr`, `raw_cpu_ptr`, `this_cpu_ptr`), and the size-dispatch macros that back `raw_cpu_*`, `__this_cpu_*`, and `this_cpu_*`.
- Dependencies are heavy on config state, arch `asm/percpu.h`, preemption assumptions, and architecture-provided scalar operations for 1/2/4/8-byte types.
- Integration role: almost every kernel subsystem using per-CPU variables depends on this behavior, either directly or via `linux/percpu.h`.
- Risks and study notes: DECLARE/DEFINE section mismatches are explicitly called out as dangerous. Weak-percpu mode adds non-obvious constraints on uniqueness and scope. Fast per-CPU operations are only safe with the documented preemption/interrupt rules.
