## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`

- **Purpose:** Preprocessor-only register offset map for AMD DCN 3.0.0 display hardware. It assigns symbolic names to MMIO register offsets and companion `*_BASE_IDX` selectors, grouped by hardware block via `addressBlock` comments. This is ABI-relevant low-level plumbing: driver code uses these constants to hit exact hardware registers.

- **Important symbols/configuration:**
  - Naming pattern is `mm<REGISTER_NAME>` for offsets and `mm<REGISTER_NAME>_BASE_IDX` for register base routing.
  - The file covers many display sub-blocks visible in this chunk: `VGA`, `DCCG`, `DC_PERFMON[0-7]`, `DMU`/`DMCU`/`DMCUB`, `MMHUBBUB`, `MCIF_WB`, `AZALIA`/HDA audio, `DCHUBBUB`, `DCN_VM_CONTEXT[0-15]`, `HUBP[0-1]`, `HUBPREQ[0-1]`, `HUBPRET[0-1]`, and cursor blocks.
  - Repeated instance patterns are explicit, not computed: e.g. `OTG0..5`, `DPPCLK0..5`, `DOMAIN0..21`, `VM_CONTEXT0..15`, `HUBP0/1`, `AZF0STREAM0..15`.
  - Some registers intentionally alias the same offset under different names, e.g. VGA indexed/data ports and legacy aliases; `regHDMICHARCLK0_CLOCK_CNTL` and `mmHDMICHARCLK0_CLOCK_CNTL` share the same value.
  - There are literal duplicate defines, e.g. `mmVGA_MEM_WRITE_PAGE_ADDR` appears twice with the same value. That suggests generated source rather than hand-maintained code.

- **Dependencies:**
  - Depends only on the C preprocessor and include guards.
  - In practical use it likely pairs with bitfield/mask headers and MMIO access helpers elsewhere, but those are not shown here.
  - `BASE_IDX` values are part of the calling convention for surrounding register access code; they distinguish register spaces even when raw offsets repeat.

- **Integration role:**
  - This header is a hardware-description table for the AMD DRM display stack.
  - Driver components for clocking (`DCCG`), power-gating (`DMU`, `DCPG`), firmware mailboxes (`DMCU`, `DMCUB`), memory hub/arbitration (`MMHUBBUB`, `DCHUBBUB`), VM/page tables (`DCN_VM_*`), scanout/fetch (`HUBP*`, `HUBPREQ*`, `HUBPRET*`), cursors, writeback, and HDA/DP audio all consume these symbols when programming registers.
  - The visible `HUBP0/1` and `HUBPREQ0/1` sections show how per-pipe register files are flattened into named constants rather than parameterized formulas.

- **Risks:**
  - No type safety or semantic protection: any caller can use the wrong register name, wrong block, or wrong `BASE_IDX`.
  - Aliased offsets make naive text search ambiguous; the same address may serve indexed-data or legacy compatibility roles.
  - Hardware-generation specificity is absolute. Using this header with non-DCN-3.0.0 programming logic would silently target wrong registers.
  - Partial chunk warning: this excerpt ends mid-definition stream (`DC_PERFMON7...`), so conclusions should stay limited to the visible register groups only.

- **Study notes:**
  - Treat the `addressBlock` comments as the real structure; the file is easier to understand block-by-block than linearly.
  - `*_BASE_IDX` is as important as the numeric offset; offsets are not globally unique.
  - Repeated families are useful anchors for understanding the display pipeline:
    - `DCCG` = clocks/DTOs/resync.
    - `DMU`/`DMCU`/`DMCUB` = microcontroller, firmware regions, interrupts, mailboxes.
    - `DCHUBBUB`/`MMHUBBUB` = hub, arbitration, VM, warmup, memory power.
    - `HUBP`/`HUBPREQ`/`HUBPRET` = per-plane fetch, TTU/prefetch, retention/read-line control.
    - `AZALIA` blocks = display audio codec/controller stream/endpoint registers.
  - Because this is generated-style data, correctness review should focus on naming/offset consistency, aliasing, and block boundaries rather than algorithmic behavior.
