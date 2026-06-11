# Research: sources/bpf-next/arch/loongarch/include/asm/loongarch.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/loongarch.h`
- Purpose/keys: master LoongArch ISA/ABI header for CPUCFG, CSR/IOCSR numbers, bitfields, exception codes, interrupt IDs, page-size encodings, FPU control bits, and helper accessors like `read_cpucfg()`, `csr_read*()`, `rdtime_*()`, `read_csr_excode()`.
- Deps/role: depends on kernel bit macros, LoongArch intrinsics, and config width; it is the architectural contract used by trap code, MMU/TLB management, timekeeping, perf, KVM, modules, and low-level asm.
- Risks/notes: correctness is highly bitfield-sensitive; there are visible typo-style names (`MATC_SHITF`, `hypervirsor`) and several macros encode ABI assumptions that must stay synchronized with hardware manuals and asm users.
