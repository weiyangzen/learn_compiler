# Research: sources/bpf-next/arch/loongarch/include/asm/vdso/arch_data.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/vdso/arch_data.h`
- Purpose/keys: VDSO-shared arch data structures, notably per-CPU `node` data in `vdso_pcpu_data` and arrayed `vdso_arch_data`.
- Deps/role: exported into VDSO data page for userspace fast paths needing lightweight topology.
- Risks/notes: size scales with `NR_CPUS`, so ABI and memory footprint both matter.
