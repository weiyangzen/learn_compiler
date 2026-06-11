# Research: sources/bpf-next/arch/powerpc/boot/treeboot-iss4xx.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/treeboot-iss4xx.c`
Purpose: ISS 4xx treeboot path. Key symbols: `ibm4xx_memstart`, `iss_4xx_fixups()`, `iss_4xx_vmlinux_alloc()`, boot CPU ID setup. Dependencies: 4xx SDRAM fixup helper, `libfdt`, 44x reset helper. Role: either trusts `/memory/reg` or probes SDRAM size, remembers kernel load address from DT memory start, and forces `platform_ops.vmlinux_alloc` to place the kernel there. Risks/study: comments note assumptions about `#address-cells = 2` and `#size-cells = 1`; allocation policy is very platform-specific.
