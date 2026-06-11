# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_ctx_masks.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_ctx_masks.h`
Bitfield map for `ARC_FARM_KDMA_CTX` (`DMA_CORE_CTX` prototype), describing one DMA context descriptor/programming window. Key configuration areas are rate limiting, power-loopback, context index/index increment, transfer control (`CTRL`), multidimensional source/destination sizes and strides, completion writeback address/data, base/offset pairs, and the large `COMMIT` control word. `COMMIT` is the most important symbol set: it controls write completion, endianness, memset, BF16/FP16, context-id increment, dimension disabling, source mirroring from destination fields, and linear mode. Dependency is on the matching regs header for addresses. Integration role is high-value: this defines how software turns a DMA request into hardware state. Risks are high because many flags alter addressing semantics; e.g. the `SRC_*_FROM_DST_*` and `DISABLE_DIM*` bits can silently reinterpret a transfer.
