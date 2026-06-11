# Research: sources/bpf-next/arch/x86/include/asm/topology.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/topology.h`
Purpose: x86 CPU/NUMA topology interface layer for scheduler, NUMA, APIC, PCI-root, and frequency-capacity code. It exposes logical/physical package/core/die identifiers via `cpu_data(cpu).topo.*`, topology domain enums (`TOPO_SMT_DOMAIN` through `TOPO_PKG_DOMAIN`), and system-wide sizing in `struct x86_topology_system x86_topo_system`.

Important symbols/configuration: `CONFIG_NUMA` gates CPU-to-node and node-to-cpumask mappings; `CONFIG_SMP` adds sibling/core/cluster/die cpumasks and SMT helpers; `CONFIG_X86_LOCAL_APIC` enables `topology_get_logical_id`; `CONFIG_SCHED_MC_PRIO` adds Intel ITMT priority hooks; `CONFIG_SMP && CONFIG_X86_64` adds hybrid/frequency capacity scaling state via static key `arch_scale_freq_key` and per-CPU `arch_freq_scale`. Many non-enabled paths compile to trivial stubs returning `0`, `1`, or `false`.

Dependencies/integration: depends on `linux/numa.h`, `linux/cpumask.h`, `asm/percpu.h`, `asm-generic/topology.h`, local APIC and scheduler infrastructure. This header is an ABI-like contract between architecture discovery code and generic scheduling/NUMA consumers.

Risks/study notes: lots of behavior is config-sensitive, so call sites must tolerate stubbed results on UP/non-NUMA builds. `topology_get_domain_shift()` treats SMT specially by returning `0`, while other domains index `dom_shifts[dom - 1]`; that offset convention is easy to misuse. The public macros are thin wrappers over `cpu_data()` fields, so field layout and initialization order matter.
