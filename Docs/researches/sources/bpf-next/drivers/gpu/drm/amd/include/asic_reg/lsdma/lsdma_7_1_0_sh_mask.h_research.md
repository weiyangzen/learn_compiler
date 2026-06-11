# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_1_0_sh_mask.h

Source group: `group-001487-47fae033f461`
Grouped report: `Docs/researches/groups/group-001487-47fae033f461_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_1_0_sh_mask.h`
Purpose: field definitions for the LSDMA 7.1.0 PIO subset. Unlike the 7.0.0 header, this file only describes the programmed-I/O copy path and status register.

Important symbols/configuration: `LSDMA_PIO_STATUS` exposes FIFO depth/progress plus error bits, including a new `ERROR_REQ_DROP` field. `LSDMA_PIO_COMMAND` is notably simplified to `COUNT`, `RAW_WAIT`, and `CONSTANT_FILL`; the 7.0.0 source/destination location and increment-control bits are absent here. Address registers remain plain 32-bit halves, and `LSDMA_PIO_CONTROL` still carries VMID/GPA/SYS/GCC/SNOOP/reuse/compression attributes for source and destination.

Dependencies: this is meant to be used with `lsdma_7_1_0_offset.h`. Any code using these macros also depends on shared register access helpers and on callers understanding the command model differences from earlier IP.

Integration role: defines the bit-level contract for PIO operations on LSDMA 7.1.0. It is the critical translation layer from driver intent into register programming and status decoding.

Risks: compatibility drift versus 7.0.0 is the main hazard. Status bit positions moved (`ERROR_INVALID_ADDR` begins at bit 11 here, not bit 8 as in 7.0.0), `CMD_PROCESSING` widened, and the command register layout changed materially. Reusing 7.0.0 decoding or command composition would yield incorrect error interpretation or malformed commands.

Study notes: this file is best read as a delta against 7.0.0. The safe takeaway is that 7.1.0 PIO command/status handling needs its own version-specific code path even if the address/control register shapes still look familiar.
