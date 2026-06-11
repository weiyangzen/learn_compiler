# Research: sources/bpf-next/arch/s390/include/asm/ipl.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/ipl.h`
Large boot/re-IPL ABI header. It defines the page-aligned packed `ipl_parameter_block`, length macros for FCP/NVMe/CCW/ECKD layouts, saved-state helpers, `enum ipl_type`, the runtime `ipl_info` descriptor, IPL report aggregation structs, and DIAG 308 subcodes/return codes. Integration spans lowcore, CIO, setup, kexec/reporting, and firmware ABI in `uapi/asm/ipl.h`; risks are layout rigidity (`__packed __aligned(PAGE_SIZE)`), version constraints (`IPL_MAX_SUPPORTED_VERSION`), and multiple transport-specific unions that must exactly match firmware contracts.
