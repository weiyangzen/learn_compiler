## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`

**Purpose:** Partial AMD GPU register-offset header for GC 9.4.3 hardware. It defines preprocessor constants mapping named graphics-core registers to numeric offsets, plus matching `*_BASE_IDX` constants used to select an address base/index.

**Important symbols/configuration:** The file starts with an MIT-style AMD copyright/license and include guard `_gc_9_4_3_OFFSET_HEADER`. Visible content is entirely `#define` data, organized by commented `addressBlock` and `base address` groups. Major visible blocks include `xcd0_gc_grbmdec`, `cpdec`, `padec`, `sqdec`, `shsdec`, `tpdec`, `gdsdec`, `rbdec`, `ea_gceadec`, `ea_gceadec2`, `rmi_rmidec`, `utcl2_*`, `tcdec`, and the beginning of `shdec`.

Registers cover GRBM control/status/reset, command processor status/ring pointers, primitive assembly and scan converter controls, SQ/SQC shader and trace/debug registers, SPI shader/wavefront controls, texture/cache blocks, GDS, render backend/tile mode configuration, graphics client/EA arbitration, RMI/UTCL2/VM paging and invalidation registers, and shader program/user-data registers for PS/VS/ES/LS. Most `*_BASE_IDX` values are `0`; visible exception: `regGCEA_ICG_CTRL_BASE_IDX` is `1`.

**Dependencies:** No visible includes or type dependencies. This is pure C preprocessor data. Its practical users are expected to include it and pass the `reg*` offsets and `*_BASE_IDX` values into register access helpers elsewhere, but those helpers are not visible in this chunk.

**Integration role:** This file is ABI/binary-tooling relevant because the constants encode hardware MMIO/register-space layout. Driver code that programs queues, shaders, VM contexts, cache invalidation, fault handling, ECC/EDC status, or debug/perf counters depends on these numeric values matching the ASIC register spec.

**Risks:** Offset changes are high risk: an incorrect constant can read or write the wrong hardware register. Several names intentionally alias the same offset, such as `regCP_RB0_RPTR`/`regCP_RB_RPTR`, many `regSQ_*` decode aliases at `0x037f`, and multiple thread-trace word aliases at `0x03b0`/`0x03b1`; consumers must not assume one symbol per address. The chunk is incomplete and ends mid-`regSPI_SHADER_USER_DATA_LS_*`, so the closing include guard and later registers are not visible.

**Study notes:** Treat this as generated or spec-derived register-map data, not behavioral code. Preserve grouping comments when comparing with hardware docs. Pay attention to address-block boundaries, repeated register families, and `BASE_IDX` differences; they are as important as the numeric offsets for correct register addressing.
