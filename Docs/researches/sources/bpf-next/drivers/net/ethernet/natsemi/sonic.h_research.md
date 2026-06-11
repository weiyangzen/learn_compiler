# Research: sources/bpf-next/drivers/net/ethernet/natsemi/sonic.h

Source group: `group-002601-3e16650c1e1a`
Grouped report: `Docs/researches/groups/group-002601-3e16650c1e1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/natsemi/sonic.h`
Purpose: Hardware definition header for the SONIC core, covering registers, command/control bits, descriptor formats, queue sizing, per-device state, and inline helpers for bus-width/endian-sensitive DMA descriptor access.

Important symbols/configuration:
- Register offsets: `SONIC_CMD`, `SONIC_DCR`, `SONIC_RCR`, `SONIC_ISR`, `SONIC_SR`, etc.
- Bit definitions for command, DCR, RCR, TCR, interrupts, and defaults like `SONIC_IMR_DEFAULT`, `SONIC_RCR_DEFAULT`.
- Descriptor ABI constants: `SIZEOF_SONIC_RR/RD/TD/CD`, field offsets like `SONIC_RD_PKTPTR_L`, `SONIC_TD_LINK`.
- Queue sizing: `SONIC_NUM_RRS`, `SONIC_NUM_RDS`, `SONIC_NUM_TDS`, `SONIC_RBSIZE`, `SIZEOF_SONIC_DESC`.
- `struct sonic_local` stores descriptor pointers, DMA addresses, skb arrays, ring indices, stats, message level, and lock.
- Inline helpers `sonic_buf_put/get()` and the higher-level `sonic_*da_*` / `sonic_*ra_*` accessors encode bus-width and endian rules.

Dependencies:
- Assumes platform files define register MMIO macros and include this header before `sonic.c`.
- Uses Linux networking/DMA types through includers.

Integration role:
- Shared ABI contract between `sonic.c` and board wrappers such as `macsonic.c` and `xtsonic.c`.
- The lack of packed C descriptor structs is intentional; access is entirely macro/inlined offset based.

Risks:
- Header comments explicitly warn that many definitions are endian-dependent and historically required machine-specific fixes.
- `SONIC_BUS_SCALE()` changes descriptor spacing fundamentally; all address arithmetic depends on it.
- `SONIC_RBSIZE` is overridable by includers (`xtsonic.c` does this), so consumers must notice compile-time specialization.

Study notes:
- Treat this as the SONIC hardware ABI reference for the subset.
- The `struct sonic_local` fields line up directly with the lifecycle in `sonic.c`; reading both together is necessary.
