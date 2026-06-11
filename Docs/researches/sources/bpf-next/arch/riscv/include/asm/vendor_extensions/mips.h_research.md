# Research: sources/bpf-next/arch/riscv/include/asm/vendor_extensions/mips.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions/mips.h`
MIPS vendor-extension declarations plus encoded hint instructions. It defines `RISCV_ISA_VENDOR_EXT_XMIPSEXECTL`, exports the MIPS vendor extension list, and publishes raw instruction encodings `MIPS_PAUSE`, `MIPS_EHB`, `MIPS_IHB`. Integration role is vendor-specific feature probing and instruction emission; risk is that these are hint-encoding conventions, not generic ISA instructions.
