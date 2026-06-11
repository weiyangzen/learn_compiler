## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a partial view of an AMDGPU MMHUB 9.4.1 register bitfield mask/shift header. It defines preprocessor constants for 32-bit hardware register fields, mostly for DAGB1 and the start of DAGB2. The visible content is data-only: no functions, types, includes, or executable logic.

Important symbols are grouped by register comments. Each field has a `__SHIFT` and matching `_MASK`, for use when composing or extracting register values. The visible DAGB1 groups cover read/write client arbitration and credits, bandwidth controls, virtual channel controls, DAGB address/data settings, clock-gating controls, pending/busy status, FIFO/credit fullness, performance counters, and reserved registers. DAGB2 begins at `// addressBlock: mmhub_dagb_dagbdec2` and repeats the same pattern for `DAGB2_RDCLI*`, `DAGB2_RD_CNTL*`, `DAGB2_WRCLI*`, and related controls.

Repeated layouts are a key study point. `DAGB*_RDCLI0..15` and `DAGB*_WRCLI0..15` share fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`. Per-VC control registers `*_VC0_CNTL..*_VC7_CNTL` similarly define `STOR_CREDIT`, `EA_CREDIT`, bandwidth enable/value fields, OSD limiter enable, and `MAX_OSD`.

Dependencies are implicit: this header is meant to be consumed by AMD DRM/MMHUB code that already knows register addresses and access helpers. It likely pairs with offset/address headers for the same ASIC block; this chunk only supplies bit positions and masks. The `L` suffix on masks means these constants participate in C integer expressions and should be handled carefully on platforms where `long` width differs, though the values are 32-bit register masks.

Integration role is ABI/binary-tooling relevant because these constants encode the hardware interface. Any wrong mask or shift changes MMIO programming semantics, affecting memory hub arbitration, TLB credit handling, clock gating, performance counters, and busy/status polling.

Risks: the file is highly repetitive and easy to corrupt with manual edits. Copy/paste errors between DAGB instances, RD/WR variants, clients, or VC indexes would compile cleanly but program the wrong hardware field. The chunk starts mid-definition and ends mid-definition, so completeness, header guards, neighboring address definitions, and later DAGB2 fields are not visible here.
