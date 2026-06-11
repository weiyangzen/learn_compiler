# Research: sources/bpf-next/drivers/net/fjes/fjes_hw.h

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fjes/fjes_hw.h`
- Purpose: Hardware ABI/driver-private contract for the FUJITSU Extended Socket device.
- Important symbols/config: register/timeout constants, EP ring macros, command buffer size macros, request/response unions, `union ep_buffer_info`, `struct ep_share_mem_info`, `struct fjes_hw_info`, `struct fjes_hw`, and all exported hardware helper prototypes.
- Dependencies: Includes netdevice/VLAN/vmalloc support and `fjes_regs.h`.
- Integration role: Defines the memory formats and helper APIs shared by `fjes_hw.c`, `fjes_main.c`, tracing, ethtool, and debugfs.
- Risks:
  - Many fields in MMIO/command/EP structures are little-endian typed but are manipulated directly in host code; callers must preserve the intended ABI.
  - EP ring fullness/emptiness semantics depend on head/tail initialization (`tail = 1`) and bespoke macros, so off-by-one mistakes would be easy.
- Study notes: `union ep_buffer_info.v1i` is the most important data structure: it defines the shared ring header, MAC/MTU/VLAN metadata, and control flags used between endpoints.
