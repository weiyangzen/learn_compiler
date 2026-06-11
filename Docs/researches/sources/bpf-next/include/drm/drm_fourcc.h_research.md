# Research: sources/bpf-next/include/drm/drm_fourcc.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_fourcc.h`
Defines `drm_format_info`, host-endian aliases for common formats, numerous inline format classification helpers, plane geometry helpers, and lookup/query APIs for format metadata. Critical fields are `num_planes`, `cpp`/`char_per_block`, block dimensions, chroma subsampling, alpha/YUV/indexed flags. It depends on `uapi/drm/drm_fourcc.h` and basic math/types, and is the central metadata layer for framebuffer validation, pitch computation, plane dimensions, and modifier-aware format logic. Risks are historical field ambiguity (`cpp` vs `char_per_block`) and that some non-linear-modifier formats intentionally report zero generic layout info.
