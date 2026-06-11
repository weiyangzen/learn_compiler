# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_enum.h

Source group: `group-001465-6675cc22ac4e`
Grouped report: `Docs/researches/groups/group-001465-6675cc22ac4e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_enum.h`

- **Purpose:** Header of symbolic `typedef enum` definitions for DCE 10.0 AMD display/GPU register field encodings. It is data-only: no functions, macros beyond the include guard, or inline logic. Its main value is replacing raw bitfield literals with named constants when programming hardware registers.

- **Important symbols/configuration:**
  - `DCIO_*` families dominate the file and cover display I/O routing, clock selection, GPIO/debug muxing, UNIPHY link settings, LVTM/A power sequencing, backlight PWM, GSL/genlock/swaplock control, GPU timer selectors, soft resets, HPD/DDC/AUX pad behavior, and external sync/debug pin muxes.
  - `COL_MAN_*` enums define color-management pipeline options: input CSC mode/type/rounding, prescale mode, output CSC target, denorm clamp, gamma correction, and manual-update locking.
  - Surface/addressing/layout enums such as `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `RowTiling`, `PipeConfig`, `NumBanks`, `MicroTileMode`, `TileSplit`, `SampleSplit`, and related `ADDR_*`-named values encode memory tiling and address-library style layout parameters.
  - Format enums such as `DepthFormat`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT` map hardware pixel/buffer/image format codes to names.
  - Debug/profiling/power enums include `DebugBlockId` plus legacy/compressed variants (`DebugBlockId_OLD`, `_BY2`, `_BY4`, `_BY8`, `_BY16`), `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, and memory power-control selectors like `MEM_PWR_FORCE_CTRL`.

- **Dependencies:** No headers are included; this file is standalone aside from normal C enum support and its include guard `DCE_10_0_ENUM_H`. Its practical dependency is on matching register definitions elsewhere in the AMD DRM stack: these values only make sense when paired with bitfield positions/masks from corresponding ASIC register headers and register-write code.

- **Integration role:** This is a low-level hardware contract layer. Driver code can use these names when composing register values for display engines, link PHYs, tiling metadata, debug routing, and format programming. Numeric assignments are the important part: they must exactly match silicon documentation. For tooling/ABI purposes, the enum *values* are stable encodings, but C enum storage size is not a safe external ABI.

- **Risks:**
  - Many enums expose `RESERVED_*` entries; using them in driver code would be unsafe or hardware-undefined.
  - The file mixes current, legacy, and compressed debug ID namespaces. Similar names with different numbering (`DebugBlockId` vs `_OLD` vs `_BY*`) are easy to confuse.
  - There are visible spelling anomalies such as `DCIOCHIP_MASIK_5BIT_*` and `COL_MAN_MULTIPLE_UPDAT_EDISABLE`, suggesting this is mechanically sourced from hardware docs and should not be “cleaned up” without checking downstream references.
  - Large families reuse similar value ranges across related enums; accidental cross-use between `BUF_*`, `IMG_*`, `SurfaceFormat`, and `ColorFormat` would compile but be semantically wrong.

- **Study notes:**
  - Read this file by domain, not top-to-bottom: `DCIO_*` display path first, then `COL_MAN_*`, then tiling/layout, then format encodings, then debug/perf/power.
  - The naming convention is useful: enum type names usually mirror a register field name, and enum members mirror that field’s legal encoded values.
  - The `ADDR_*`/tiling enums and format enums are especially relevant for binary tooling, packet decoding, or register-dump interpretation because they turn opaque numeric fields into meaningful layout/format descriptions.
  - The absence of comments per enum means the real semantics live in surrounding register definitions and programming sites; this header is best treated as a decode table.
