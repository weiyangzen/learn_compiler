# Research: sources/bpf-next/include/linux/fsl-diu-fb.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl-diu-fb.h`
Purpose: Freescale DIU framebuffer userspace/kernel interface and register layout.
Key symbols/config: ioctl payload structs and commands (`MFB_SET_*`, old pixfmt compat constants), kernel-only `struct diu_ad` descriptor layout, `struct diu` MMIO map, and mode constants `MFB_MODE0/1`.
Dependencies/integration: userspace ABI for framebuffer control plus in-kernel driver access to packed big-/little-endian descriptor/register fields.
Risks/study notes: ioctl backward-compatibility is explicit because historic command encodings were wrong. Packed hardware structs and mixed endianness fields make alignment and access method correctness important.
