# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_enum.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_enum.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_enum.h/chunk-5fc091108fce-00001-of-00002_research.md` |
| 2 | 262144-333123 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_enum.h/chunk-5fc091108fce-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5fc091108fce-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_enum.h` (partial chunk)

Purpose: this header is a hardware-description table for AMD DCE 11.0 display/IO registers. It defines hundreds of `typedef enum` types whose constants encode legal bitfield values for register programming; there is no executable logic here.

Important symbols/configuration: the file uses a strict `FIELDNAME_VARIANT = literal` pattern and an include guard `DCE_11_0_ENUM_H`. Visible enum families cluster by display block prefix, which is the main way to study it:
- `CRTC_*`: scanout/timing/interrupt/trigger/update-lock/test-pattern control.
- `DCP_*`, `FMT_*`, `LB*`, `SCL_*`, `BLND_*`, `COL_MAN_*`, `UNP_*`: graphics surface format, LUT/gamma/CSC, line-buffer, scaler, blender, color-management, and unpack/rotation state.
- `DCIO_*`, `TMDS_*`, `DIG_*`, `HDMI_*`, `DP_*`, `DPHY_*`: external interface muxing, TMDS/HDMI/DisplayPort transport, AUX, PHY, training, CRC/test modes.
- `AFMT_*`, `AZALIA_*`, `OUTPUT_STREAM_DESCRIPTOR_*`: HD-audio/Azalia codec and stream formatting/control.
- `DebugBlockId`: hardware debug block selector IDs, likely for internal trace/debug muxes.

Dependencies: the header is standalone in this chunk and has no includes. Its real dependency is on register-definition code elsewhere that packs these numeric values into MMIO bitfields. These enums are effectively part of the driver-to-hardware ABI: the integers must exactly match silicon documentation.

Integration role: consumers include this header to avoid magic numbers when programming ASIC registers. The naming ties each enum to a specific register field, so call sites can write symbolic values while preserving exact encodings. Because many values are `0x0/0x1` booleans or small mux selectors, this file is likely shared across low-level register write helpers and mode-setting/display pipeline code.

Risks:
- Reserved encodings appear frequently; using them accidentally can produce undefined hardware behavior.
- There are visible spelling/legacy oddities (`PROGRASSIVE`, `MASIK`, duplicated “reserved” forms, long awkward names), so this looks generated/document-derived rather than hand-curated; do not normalize names casually because downstream code may depend on exact identifiers.
- Similar enums repeat across blocks with slightly different semantics; prefix discipline matters.
- Since this is a partial chunk, some enum families are cut off mid-definition, so do not assume completeness from this view alone.

Study notes: treat it as a lookup catalog, not logic. For reverse-engineering or patch review, first locate the block prefix (`CRTC`, `DCP`, `DP`, `AZALIA`, etc.), then map the exact register field name to its enum. The most meaningful content here is the hardware state space: mux sources, polarity bits, enable/disable flags, pixel formats/depths, interrupt ack/mask behavior, and transport/training modes.

### Chunk 2: `chunk-5fc091108fce-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_enum.h`

Partial-view note: this chunk is the tail of a generated hardware enum header for AMD DCE 11.0. Its purpose is to give symbolic names to register field encodings used elsewhere in the DRM/AMDGPU stack. The content is ABI-like: the numeric values are the interface to hardware, so stability and exactness matter more than code structure.

Important symbols/configuration:
- `DebugBlockId` plus `DebugBlockId_BY2/_BY4/_BY8/_BY16` enumerate debug/perf routing targets at different aggregation granularities. Names like `TCP*`, `TCC*`, `TA*`, `TD*`, `LDS*`, `SPS*` imply shader/cache/texture pipeline blocks; `_BY*` variants look like compressed views for wider instance grouping.
- Surface/address configuration enums define tiling/layout encodings: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `MacroTileAspect`, `TileSplit`, `SampleSplit`, `MicroTileMode`.
- Format enums define how registers describe memory/image formats: `DepthFormat`, `ZFormat`, `StencilFormat`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, `IMG_NUM_FORMAT`, plus `CmaskMode` and export formats.
- Cache/perf/memory policy enums: `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `MEM_PWR_*`.
- Display-control enums cover hotplug/debug/reset/I2C/blender control: `HPD_INT_*`, `DPDBG_*`, many `*_SOFT_RESET`, `DCO_DBG_*`, `DOUT_I2C_*`, `BLNDV_*`.

Dependencies and integration role:
- No executable logic appears here; this header depends only on C enum semantics and an include guard.
- Its real consumers are register-definition macros, MMIO pack/unpack helpers, display engine code, tiling/address library code, performance/debug plumbing, and I2C/DDC/display pipeline control paths elsewhere in the driver.
- The repeated “reserved” and “unused” members show this file mirrors hardware bit encodings directly rather than offering a normalized software API.

Risks:
- Renumbering, deleting, or “cleaning up” reserved/unused entries would silently break register programming.
- Similar-but-distinct enums (`ColorFormat` vs `SurfaceFormat`, `BUF_*` vs `IMG_*`, `DebugBlockId` vs `_BY*`) make misuse easy if types are erased or cast loosely.
- Generated naming is inconsistent in places (`TCAA` vs `TCA`, `DIGA_FE`/`DIGA_BE`, long `DOUT_I2C_*` spellings), which raises copy/paste risk in call sites.
- Partial chunk only: relationships to earlier enums/macros in the same file are not visible here.

Study notes:
- Read this as a hardware vocabulary file, not hand-authored business logic.
- Grouping by subsystem helps: debug block routing, surface/tiling, format encoding, perf/cache/memory policy, display/reset/I2C/blending.
- When tracing a register field in driver code, matching the exact enum family is critical because many values overlap numerically but mean different things.
