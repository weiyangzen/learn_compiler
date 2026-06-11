# Research: sources/bpf-next/drivers/net/fjes/fjes_regs.h

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fjes/fjes_regs.h`
- Purpose: MMIO register map and bitfield definitions for the Extended Socket device.
- Important symbols/config: register offsets `XSCT_*`, bitfield unions `REG_OWNER_EPID`, `REG_MAX_EP`, `REG_DCTL`, `REG_CR`, `REG_CS`, `REG_ICTL`, interrupt masks `REG_ICTL_MASK_*`, `REG_IS_MASK_*`, and `wr32`/`rd32` helpers.
- Dependencies: Used directly by `fjes_hw.c` and indirectly by ethtool register dumps.
- Integration role: Serves as the ABI boundary between the software driver and the hardware register block.
- Risks:
  - Bitfield layout over `__le32` is compiler/ABI-sensitive; Linux commonly tolerates this in driver-private code, but it is less explicit than mask/shift logic.
  - `wr32`/`rd32` rely on a local variable named `hw`, so they are context-sensitive macros.
- Study notes: The device appears command-driven: request/response buffer addresses are programmed once, then control flows through `XSCT_CR/CS` and interrupt registers.
