# Research: sources/bpf-next/arch/loongarch/include/uapi/asm/hwcap.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/uapi/asm/hwcap.h`
- Purpose/keys: userspace HWCAP bit assignments for CPUCFG, LAM, UAL, FPU, LSX/LASX, CRC32, crypto, virtualization, LBT, PTW, LSPW, SCQ, and LAM_BH.
- Deps/role: exposed through ELF auxv/capability reporting; set by CPU probe code.
- Risks/notes: must track `elf_hwcap` population exactly.
