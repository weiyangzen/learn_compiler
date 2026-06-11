# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma3_core_regs.h

Source group: `group-000988-9797cf90a62a`
Grouped report: `Docs/researches/groups/group-000988-9797cf90a62a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma3_core_regs.h`
- Purpose: register map for `DMA3_CORE` at base `0x560000`, again representing a DMA execution block.
- Important symbols/configuration: identical register families to `DMA2_CORE`: config, LBW outstanding limit, source/destination base pointers, multidimensional transfer sizes/strides, `COMMIT`, write-completion address/data, security/protection knobs, outstanding/inflight/QoS controls, rate limiting, error capture, status, and debug counters/state.
- Dependencies: header-only constant definitions; relies on other code for register field semantics and actual MMIO operations.
- Integration role: provides the per-engine address constants required to program DMA3 transfers and inspect its state/errors.
- Risks: the strong similarity across DMA cores means address-family mixups are the primary hazard; because nothing here encodes types or ranges, misuse is compile-time invisible.
- Study notes: once one `DMA*_CORE` header is understood, the rest are mostly base-address substitutions; focus on the transfer geometry and completion/error registers.
