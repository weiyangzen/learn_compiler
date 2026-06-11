# Research: sources/bpf-next/arch/s390/include/asm/kexec.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/kexec.h`
s390 kexec/kdump contract header. It sets memory limits, GFP policy, crashkernel alignment (`HPAGE_SIZE`), `KEXEC_ARCH`, the `s390_load_data` staging struct, relocation APIs, `kimage_arch` storage, and config-gated hooks for crash resource protection and `kexec_file` relocation/add-cleanup. Integration spans IPL reporting, signature verification, relocation processing, and crash dump teardown; risks are strong ABI coupling to 31-bit control-memory limits and architecture-specific loader flows.
