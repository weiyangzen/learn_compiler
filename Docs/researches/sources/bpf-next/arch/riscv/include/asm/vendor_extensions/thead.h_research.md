# Research: sources/bpf-next/arch/riscv/include/asm/vendor_extensions/thead.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/vendor_extensions/thead.h`
T-Head vendor-extension declarations and instruction-encoding helpers. It defines `XTHEADVECTOR`, exports the T-Head list, optionally declares `disable_xtheadvector()`, and hardcodes vector-0.7.1 encodings like `THEAD_VSETVLI_T4X0E8M8D1`, `THEAD_VSB_*`, and `THEAD_VLB_*`. Integration role is crucial for nonstandard vector support in `vector.h`; study point is that this header exists specifically because standard encodings/toolchain output are not fully compatible.
