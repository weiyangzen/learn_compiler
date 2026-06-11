# Research: sources/bpf-next/arch/loongarch/include/asm/numa.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/numa.h`
- Purpose/keys: NUMA address/node helpers `pa_to_nid()` and `nid_to_addrbase()`, plus NUMA CPU mapping declarations and no-op fallbacks when `CONFIG_NUMA` is off.
- Deps/role: integrates firmware-discovered topology with CPU/node registration and memory placement.
- Risks/notes: `pa_to_nid()` hardcodes top-address nibble extraction with `NODE_ADDRSPACE_SHIFT 44`; that encoding is platform-policy, not generic LoongArch behavior.
