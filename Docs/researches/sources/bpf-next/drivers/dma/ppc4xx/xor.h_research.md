# Research: sources/bpf-next/drivers/dma/ppc4xx/xor.h

Source group: `group-001268-8fefb01e09ef`
Grouped report: `Docs/researches/groups/group-001268-8fefb01e09ef_research.md`

## `sources/bpf-next/drivers/dma/ppc4xx/xor.h`
- **Purpose:** Register, bitfield, and descriptor definitions for the PPC440SPe XOR accelerator.
- **Important symbols/configuration:** `XOR_MAX_OPS` is 16 operands per command block. Control/status bits include `XOR_CBCR_*`, `XOR_SR_*`, `XOR_CRSR_*`, and `XOR_IE_*`. The core hardware formats are `struct xor_cb` and `struct xor_regs`.
- **Dependencies:** Used by `adma.c` to build XOR command blocks, detect completion/error states, link command chains, and program the XOR engine.
- **Integration role:** This header supplies the binary ABI for the XOR path, including operand arrays (`ops[16]`) and link/target fields used in software-built chains.
- **Risks:** `struct xor_cb` is packed and mixes link/control/operand state tightly; any field misuse directly corrupts hardware execution. The driver relies on `cbc` low bits as operand count and on high bits for control, so masking/order matters.
- **Study notes:** Compared with `dma.h`, this path is simpler structurally: one XOR CB can hold many operands, and linked-list execution is native, which explains why `adma.c` treats XOR submission very differently from DMA FIFO submission.
